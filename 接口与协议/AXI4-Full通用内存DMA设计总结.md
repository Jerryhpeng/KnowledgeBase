---
title: AXI4-Full通用内存DMA设计总结
date: 2026-11-26
category: 接口与协议
tags: [AXI, AXI4, DMA, RTL, DDR]
---

# AXI4-Full通用内存DMA设计总结

## 概述

`AXI_DMA` 是一个面向**内存映射类 AXI4-Full 从设备**（如 DDR MIG、AXI BRAM 等）的通用主设备（Master）DMA 封装，由相互独立的写通道 `AXI_WR_MDA` 与读通道 `AXI_RD_DMA` 组成。

核心目标是将 AXI4-Full 的五通道握手、4 KiB 边界约束、最大突发长度拆分、Outstanding 并发计数与响应回收集中在 DMA 内部，向上层业务模块提供统一的**“地址对齐前提下按字节长度搬运”**的命令/数据流接口，便于业务复用和后端内存设备替换。

## 硬件结构与数据/控制通路

### 1. 总体架构

```mermaid
flowchart LR
    U["用户业务模块"]
    subgraph DMA["AXI_DMA"]
        W["AXI_WR_MDA (写通道)<br/>命令拆分 + AW/W 解耦 + 写数据 FIFO"]
        R["AXI_RD_DMA (读通道)<br/>命令拆分 + AR 派发 + 读数据 FIFO"]
    end
    S["AXI4-Full 内存类从设备<br/>(DDR MIG / AXI BRAM)"]

    U -->|"写命令 / 写数据 + keep"| W
    W -->|"wr_busy / wr_done / wr_error"| U
    U -->|"读命令"| R
    R -->|"读数据 + rd_last / rd_busy / rd_error"| U
    W -->|"AW / W"| S
    S -->|"B"| W
    R -->|"AR"| S
    S -->|"R"| R
```

- **读写全双工并发**：写通道与读通道各自独立维护命令寄存器、拆分逻辑、Outstanding 计数器和数据 FIFO，可同时执行一条写命令和一条读命令。
- **单方向单命令 + 命令内多突发 Outstanding**：同一方向在当前用户命令结束前拉低 `o_*_cmd_ready`，但单条大命令内部可连续派发多笔 AXI 突发（由 `MAX_OUTSTANDING_CNT` 控制在途突发数），隐藏后端内存访问延迟。

### 2. 地址对齐前提下的按字节搬运机制

设单拍数据字节数为 `AXI_BYTE = AXI_DATA_WIDTH / 8`，对齐位宽为 `AXI_BEAT_ENCODER = clog2(AXI_BYTE)`（例如 128 bit 下每拍 16 B，`AXI_BEAT_ENCODER = 4`）：

1. **起始地址对齐约束**：用户输入的 `i_cmd_addr`（Byte 为单位）必须按 `AXI_BYTE` 对齐（低 `AXI_BEAT_ENCODER` 位为 0）；`i_cmd_len` 以 Byte 为单位且必须大于 0。
2. **总拍数向上取整**：命令握手时将字节数统一换算为整拍数：
   ```verilog
   cur_len_beat <= ({1'b0, i_cmd_len} + (AXI_BYTE - 1)) >> AXI_BEAT_ENCODER;
   ```
   底层 AXI 始终按整拍 `INCR` 突发访问（`m_axi_awsize / arsize = AXI_BEAT_ENCODER`，`burst = 2'b01`）。
3. **写方向按字节生效（`keep -> wstrb`）**：
   - 用户按总拍数 `N` 输入写数据，同时通过 `i_user_data_keep`（位宽 `AXI_DATA_WIDTH / 8`，bit0 对应最低字节）标出每拍有效字节。
   - `{i_user_data_keep, i_user_data}` 一起写入 FWFT 数据 FIFO，出队后直接驱动 `m_axi_wstrb` 与 `m_axi_wdata`。非整拍长度的末拍仅拉高有效字节掩码，避免覆写相邻内存。
4. **读方向按字节截取（`o_rd_data_last` + 上层截尾）**：
   - 后端按整拍返回数据并经 FWFT 读 FIFO 送给用户；`user_remain_beats` 跟踪整条用户命令的剩余拍数，生成整条命令级别的 `o_rd_data_last`（区别于单笔 AXI 突发的 `m_axi_rlast`）。
   - 上层在收到末拍时按 `i_rd_cmd_len` 截取低位有效字节；须保证末拍覆盖的整拍地址范围 `[addr, addr + N * AXI_BYTE - 1]` 均处于后端合法地址空间内。

### 3. 自动突发拆分与 4 KiB 边界处理

写、读通道共用同一套组合拆分逻辑，在每次发送 AW / AR 前计算当前突发拍数：

```verilog
beat_to_4k     = (13'h1000 - cur_addr[11:0]) >> AXI_BEAT_ENCODER;
burst_beats_4k = (cur_len_beat > beat_to_4k) ? beat_to_4k : cur_len_beat;
burst_beats    = (burst_beats_4k > AXI_BURST_LEN) ? AXI_BURST_LEN : burst_beats_4k;
```

- 每次 `AW` 或 `AR` 握手后更新地址与剩余拍数：
  - `cur_addr <= cur_addr + (burst_beats << AXI_BEAT_ENCODER)`
  - `cur_len_beat <= cur_len_beat - burst_beats`
- 由此保证任意长度、任意对齐起址均满足 AXI4 单笔突发不超过 256 拍且不跨 4 KiB 地址边界。

### 4. 写通路（`AXI_WR_MDA`）与读通路（`AXI_RD_DMA`）控制细节

| 通路 | 核心缓冲结构 | 控制与结束机制 |
| --- | --- | --- |
| 写通路 `AXI_WR_MDA` | 1. `aw_fifo`（深度 16、9 bit、`std` 模式）：在拉高 `m_axi_awvalid` 同拍写入 `burst_beats`，解耦 AW 派发与 W 发送<br>2. `data_fifo`（默认深度 512、`fwft` 模式）：缓存 `{keep, data}`，`o_user_data_ready = ~prog_full` | - W 通道从 `aw_fifo` 取出拍数，维护 `wr_burst_active`、`axi_send_cnt` 与 `m_axi_wlast`<br>- `outstanding_cnt` 随 `AW` 握手 +1、`B` 握手 -1（`m_axi_bready` 复位后常高）<br>- 当 `axi_b_active && outstanding_cnt == 1 && cur_len_beat == 0` 时拉高一拍 `o_wr_done`，随后恢复 `o_cmd_ready` 并清零 `o_wr_busy`<br>- 任意非 `OKAY`（`bresp != 2'b00`）置位 `o_wr_error`，保持至下条写命令握手或复位 |
| 读通路 `AXI_RD_DMA` | `data_fifo`（默认深度 512、`fwft` 模式）：缓存 `m_axi_rdata`，`m_axi_rready = ~prog_full` 对后端反压 | - `outstanding_cnt` 随 `AR` 握手 +1、`R` 末拍（`rvalid && rready && rlast`）握手 -1<br>- `user_remain_beats` 跟踪整条用户命令剩余拍数并生成 `o_rd_data_last`<br>- 用户接收末拍（`o_rd_data_valid && i_rd_data_ready && o_rd_data_last`）后释放 `o_cmd_ready` 并清零 `o_rd_busy`<br>- 任意非 `OKAY`（`rresp != 2'b00`）置位 `o_rd_error`，保持至下条读命令握手或复位 |

## 核心参数与接口要点

### 关键参数

| 参数 | 默认值 | 说明与约束 |
| --- | --- | --- |
| `AXI_ID_WIDTH` | `4` | AXI 事务 ID 位宽，不区分事务时用户侧可固定接 0 |
| `AXI_DATA_WIDTH` | `128` | AXI 与用户数据位宽，须与后端从机一致（按 8 的整数倍、2 的幂配置） |
| `AXI_ADDR_WIDTH` | `32` | 字节地址位宽，须与后端地址空间匹配（如 MIG 2 GiB 为 31 bit、1 GiB 为 30 bit） |
| `AXI_BURST_LEN` | `256` | 单笔突发最大拍数，范围 `1~256` |
| `MAX_OUTSTANDING_CNT` | `8` | 单方向在途突发数上限，范围 `1~15`（受 4 bit `outstanding_cnt` 与深度 16 的 `aw_fifo` 限制） |
| `DATA_FIFO_DEPTH` | `512` | 读写数据 FIFO 深度（拍），须满足 `xpm_fifo_sync` 配置要求 |
| `DATA_PROG_FULL` | `500` | 近满反压阈值，须为反压生效延迟预留足够余量 |

### 用户侧接口契约

- **命令通道**：`i_*_cmd_id / addr / len / valid` + `o_*_cmd_ready`，标准 `valid/ready` 握手，等待期间保持命令字段不变。
- **写数据通道**：`i_user_data / i_user_data_keep / i_user_data_valid` + `o_user_data_ready`；支持命令与首拍数据同时发起，也支持在第二条命令等待 `o_wr_cmd_ready` 期间提前按序送数入写 FIFO。
- **读数据通道**：`o_rd_data / o_rd_data_last / o_rd_data_valid` + `i_rd_data_ready`；仅在 `valid && ready && last` 同时有效时判定整条读命令完成。
- **状态通道**：`o_wr_busy / o_wr_done / o_wr_error`、`o_rd_busy / o_rd_error`。

## 使用注意事项与优化方向

### 使用前提与易踩坑点

1. **严格地址对齐与非零长度**：
   - 本模块不含非对齐移位拼接器（Unaligned Shifter），若 `i_cmd_addr` 未按 `AXI_BYTE` 对齐，会破坏 `beat_to_4k` 估算及整拍字节映射。
   - `i_cmd_len` 不允许为 `0`（为 0 时 `cur_len_beat = 0`，会导致命令完成标志无法触发、`o_cmd_ready` 卡死）。
2. **后端从设备假设**：要求后端支持整拍 `INCR` 突发，且同一方向的响应按发送顺序返回（不处理乱序 ID 重排）。
3. **末拍越界检查**：非整拍读写仍按整拍访问后端，需确保末拍对齐地址不越出后端有效地址空间。
4. **XPM FIFO 复位要求**：当前实现未引出 `xpm_fifo_sync` 的 `wr_rst_busy / rd_rst_busy`，系统复位释放后应满足 XPM FIFO 的复位保持与就绪时序；跨 Vivado 版本迁移时需核对 `xpm_fifo_sync` 模板参数。

### 资源与实测参考（K7 + Vivado 2017.4）

- **纯 DMA 资源占用**（`xc7k325tffg900-2`，128 bit、512 深度 FIFO）：写通道 300 LUT / 360 FF / 2.5 BRAM Tile，读通道 298 LUT / 202 FF / 2 BRAM Tile，合计 **598 LUT / 562 FF / 4.5 BRAM Tile**。
- **带宽参考**（200 MHz 用户时钟、128 bit 接 MIG 仿真，理论峰值 3200 MB/s）：64 KiB 单命令写约 **3046 MB/s**、读约 **3172 MB/s**（利用率 >95%）。

### 已知局限与后续扩展方向

- **单方向单命令模型**：连续小包搬运时需逐条等待完成再收下一条命令，会拉低有效吞吐；如有高频小包需求，可增加命令 FIFO 与多命令完成跟踪机制。
- **写突发切换空拍**：`aw_fifo` 当前为 `std` 模式（1 拍读延迟）且在 `axi_send_cnt == 0` 后发起读请求，导致相邻写突发在 W 通道间存在少量切换空拍；若追求短突发极致无缝连发，可将 `aw_fifo` 改为 FWFT 并在 `wlast` 握手拍直接预取下一笔拍数。
- **非对齐搬运扩展**：若未来需支持任意非对齐起始地址，可在用户侧与 DMA 之间外挂字节移位/首尾掩码生成桥接层，保持底层整拍 AXI DMA 简洁稳定。

## 相关链接

- [[MOC-接口与协议]]
