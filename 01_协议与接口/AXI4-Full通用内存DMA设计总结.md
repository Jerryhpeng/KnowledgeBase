---
title: AXI4-Full通用内存DMA设计总结
date: 2026-12-08
category: 01_协议与接口
tags: [AXI, AXI4, DMA, RTL, DDR]
---

# AXI4-Full通用内存DMA设计总结

## 概述

`axi_dma_top` 是一个面向**内存映射类 AXI4-Full 从设备**（如 DDR MIG、AXI BRAM 等）的通用 Master DMA 封装，由完全独立的写通道 `axi_wr_dma` 与读通道 `axi_rd_dma` 组成。

它的设计目标非常聚焦：把 AXI4-Full 繁琐的五通道握手、**4 KiB 地址边界约束**、**最大 256 拍突发拆分**、**Outstanding 在途并发计数**以及响应回收全部收口在 DMA 内部；向上层业务模块只暴露一套干净的**「地址对齐前提下按字节长度搬运」**的同步命令/数据流接口，便于业务跨平台复用与后端存储器件替换。

---

## 总体架构与数据/控制通路

![[AXI4-Full通用内存DMA数据通路图.svg]]

整个模块运行在 **单同步时钟域（`i_clk`）** 内，读写两条通路在命令寄存器、拆分逻辑、在途计数器与数据 FIFO 上完全解耦，支持全双工并发：

- **写通路闭环（绿实线 + 橙虚线）**：`写命令拆分与 AW 派发` 将用户写命令按 4 KiB 边界和最大突发长度拆成多笔 `AW` 突发并下发，同时把每笔拍数 `burst_beats` 写入 `aw_fifo`；用户写数据与 `keep` 经 `写数据 FIFO`（FWFT）缓存后，由 `W 通道发送与 B 响应` 按 `aw_fifo` 出队拍数驱动 `m_axi_wdata / wstrb / wlast`；收到 `B` 响应后在途计数减一，最后一笔 `B` 握手完成后拉高 1 拍 `o_wr_done` 并恢复 `o_cmd_wr_ready`。
- **读通路闭环（蓝实线 + 橙虚线）**：`读命令拆分与 AR 派发` 持续拆分并下发 `AR` 突发（受 `MAX_OUTSTANDING_CNT` 限流）；后端返回的 `m_axi_rdata` 进入 `读数据 FIFO`（以 `~prog_full` 驱动 `m_axi_rready` 反压），每收到一次 `rlast` 握手即回收一笔在途计数；`读输出与尾拍生成` 通过 `user_remain_beats` 精确生成整条用户命令级别的 `o_rd_data_last`，末拍握手后释放 `o_cmd_rd_ready`。

---

## 核心设计重点

### 1. 地址对齐前提下的按字节搬运机制

> **核心思路**：底层 AXI 永远只做规整的整拍 `INCR` 突发，把非整拍字节长度的差异分别交给写方向的 `wstrb` 与读方向的整命令 `rd_last` 消化，避免引入昂贵的非对齐移位拼接逻辑。

设单拍数据字节数为 `AXI_BYTE = AXI_DATA_WIDTH / 8`，对齐位宽为 `AXI_BEAT_ENCODER = clog2(AXI_BYTE)`（如 128-bit 下每拍 16 B，`AXI_BEAT_ENCODER = 4`）：

1. **起始地址对齐与拍数换算**：要求用户输入的 `i_cmd_*_addr`（Byte 为单位）按 `AXI_BYTE` 对齐，`i_cmd_*_len > 0`；命令握手时统一向上取整为总拍数：
   ```verilog
   cur_len_beat <= ({1'b0, i_cmd_len} + (AXI_BYTE - 1)) >> AXI_BEAT_ENCODER;
   ```
   底层固定按整拍 `INCR` 访问（`awsize / arsize = AXI_BEAT_ENCODER`，`awburst / arburst = 2'b01`）。
2. **写方向按字节生效（`keep -> wstrb`）**：用户将 `{i_user_data_keep, i_user_data}` 一并写入 FWFT `写数据 FIFO`，出队后直接驱动 `m_axi_wstrb` 与 `m_axi_wdata`；非整拍末拍仅拉高有效字节掩码，防止覆写相邻地址。
3. **读方向整命令截尾（`o_rd_data_last`）**：`user_remain_beats` 追踪整条用户读命令的剩余拍数，生成命令级 `o_rd_data_last`（区别于单笔 AXI 突发的 `m_axi_rlast`）；上层在收到末拍时按 `i_cmd_rd_len` 截取低位有效字节即可。

### 2. 自动突发拆分与 4 KiB 边界约束

> **核心思路**：读写共用一套极简组合边界计算，在每次发 `AW` / `AR` 前同时取「距 4 KiB 边界剩余拍数」「命令剩余拍数」「最大突发长度」三者最小值。

```verilog
beat_to_4k     = (13'h1000 - cur_addr[11:0]) >> AXI_BEAT_ENCODER;
burst_beats_4k = (cur_len_beat > beat_to_4k) ? beat_to_4k : cur_len_beat;
burst_beats    = (burst_beats_4k > AXI_BURST_LEN) ? AXI_BURST_LEN : burst_beats_4k;
```

每次 `AW` 或 `AR` 握手后同步推进状态：
- `cur_addr     <= cur_addr + (burst_beats << AXI_BEAT_ENCODER);`
- `cur_len_beat <= cur_len_beat - burst_beats;`

由此确保任意长度、任意对齐起址均严格满足 AXI4 规范（单笔 `≤ 256` 拍且绝不跨 4 KiB 边界）。

### 3. 写通路（`axi_wr_dma`）：`AW/W` 解耦与 `B` 响应回收

> **核心思路**：用极浅的 `aw_fifo` 把地址派发（`AW`）和数据发送（`W`）解耦，使 `AW` 可以按 `MAX_OUTSTANDING_CNT` 提前流水发包，隐藏 DDR/MIG 的写地址延迟。

- **双 FIFO 协作**：
  - `aw_fifo`（深度 16、位宽 9 bit、`std` 模式）：在拉高 `m_axi_awvalid` 同拍写入 `burst_beats`，`W` 通道按需出队维护 `wr_burst_active`、`axi_send_cnt` 与 `m_axi_wlast`。
  - `data_fifo`（默认深度 512、`fwft` 模式、BRAM）：缓存 `{keep, data}`，通过 `o_user_data_ready = ~data_fifo_prog_full` 向上游反压。
- **在途计数与收尾**：`outstanding_cnt` 随 `AW` 握手 `+1`、`B` 握手 `-1`（`m_axi_bready` 复位后常高）。仅当 `axi_b_active && outstanding_cnt == 1 && cur_len_beat == 0` 时拉高一拍 `o_wr_done`，随后恢复 `o_cmd_wr_ready` 并清零 `o_wr_busy`。任意 `m_axi_bresp != 2'b00` 均置位 `o_wr_error`，保持至下条写命令握手或复位。

### 4. 读通路（`axi_rd_dma`）：在途限流与命令级尾拍

> **核心思路**：`AR` 通道只要剩余拍数非零且在途数未满就持续派发；`R` 通道用 BRAM FWFT FIFO 吸收后端突发并用 `prog_full` 安全反压。

- **单 FIFO + 反压**：`data_fifo`（默认深度 512、`fwft` 模式、BRAM）直接缓存 `m_axi_rdata`，`m_axi_rready = ~data_fifo_prog_full` 预留反压裕量。
- **在途计数与完成**：`outstanding_cnt` 随 `AR` 握手 `+1`、`R` 末拍（`rvalid && rready && rlast`）握手 `-1`；用户端在 `o_rd_data_valid && i_rd_data_ready && o_rd_data_last` 握手后释放 `o_cmd_rd_ready` 并清零 `o_rd_busy`。任意 `m_axi_rresp != 2'b00` 均置位 `o_rd_error`。

---

## 核心参数与用户接口契约

### 关键参数（`axi_dma_top`）

| 参数 | 默认值 | 说明与约束 |
| --- | --- | --- |
| `AXI_ID_WIDTH` | `4` | AXI 事务 ID 位宽；不区分事务时用户侧可固定接 0 |
| `AXI_DATA_WIDTH` | `128` | AXI 与用户数据位宽（8 的整数倍且为 2 的幂），须与从机一致 |
| `AXI_ADDR_WIDTH` | `32` | 字节地址位宽，须匹配后端地址空间（如 MIG 2 GiB 为 31 bit） |
| `AXI_BURST_LEN` | `256` | 单笔突发最大拍数，范围 `1~256` |
| `MAX_OUTSTANDING_CNT` | `8` | 单方向在途突发数上限，范围 `1~15`（受 4-bit 计数器与深度 16 的 `aw_fifo` 限制） |
| `DATA_FIFO_DEPTH` | `512` | 读写数据 FIFO 深度（拍），须符合 `xpm_fifo_sync` 规范 |
| `DATA_PROG_FULL` | `500` | 近满反压阈值，须为上游/后端反压生效延迟预留裕量 |

### 用户接口要点

- **写通道**：`i_cmd_wr_id / addr / len / valid` + `o_cmd_wr_ready`；写数据口 `i_user_data / keep / valid` + `o_user_data_ready`（允许命令与首拍数据同拍发起，也允许在等待下条命令 `ready` 期间提前按序送数入写 FIFO）；状态口 `o_wr_busy / o_wr_done / o_wr_error`。
- **读通道**：`i_cmd_rd_id / addr / len / valid` + `o_cmd_rd_ready`；读数据口 `o_rd_data / last / valid` + `i_rd_data_ready`；状态口 `o_rd_busy / o_rd_error`。

---

## 工程避坑、实测数据与扩展方向

### 避坑与使用约束

| 风险点 | 硬件根因 | 正确设计 / 使用方式 |
| --- | --- | --- |
| **非对齐起址错乱** | 模块不含 Unaligned Shifter，未按 `AXI_BYTE` 对齐会破坏 `beat_to_4k` 计算与字节映射 | 严格保证 `i_cmd_*_addr` 低 `AXI_BEAT_ENCODER` 位为 `0` |
| **零长度命令卡死** | `i_cmd_*_len == 0` 时 `cur_len_beat = 0`，完成条件永远无法触发 | 上层必须保证 `i_cmd_*_len > 0` |
| **末拍越界访问** | 非整拍读写仍按整拍访问后端从机 | 确保末拍覆盖的整拍地址 `[addr, addr + N*AXI_BYTE - 1]` 处于合法地址空间 |
| **乱序 ID 不兼容** | 写/读通道未实现按 ID 重排，默认从机同方向按序返回响应 | 接入顺序返回响应的内存从机（如 DDR MIG / AXI BRAM） |
| **XPM FIFO 复位期写入** | 当前未引出 `wr_rst_busy / rd_rst_busy` | 复位释放后预留足够 XPM 复位稳定周期再发命令与数据 |

### 资源与带宽实测参考（K7 `xc7k325tffg900-2` + Vivado 2017.4）

- **纯 DMA 资源占用**（128-bit、512 深度 FIFO）：写通道 300 LUT / 360 FF / 2.5 BRAM，读通道 298 LUT / 202 FF / 2 BRAM，合计 **598 LUT / 562 FF / 4.5 BRAM Tile**。
- **带宽利用率**（200 MHz × 128-bit 接 MIG 仿真，理论峰值 3200 MB/s）：64 KiB 单命令写约 **3046 MB/s**、读约 **3172 MB/s**（**> 95% 峰值利用率**）。

### 后续优化方向

1. **消除写突发切换空拍**：将 `aw_fifo` 改为 FWFT 模式并在 `m_axi_wlast` 握手拍预取下一笔拍数，消除 `std` 模式 1 拍读延迟带来的短突发切换气泡。
2. **多命令排队**：当前为单方向单命令模型；若面临高频小包场景，可在前端增加命令 FIFO 与多命令完成跟踪。
3. **任意非对齐扩展**：若未来需要非对齐起址搬运，在用户侧与 `axi_dma_top` 之间外挂独立的字节移位与首尾掩码桥接层，保持底层整拍 DMA 简洁稳定。

---

## 相关链接

- [[MOC-协议与接口]]
- [[NVMe Host FPGA设计重点总结]]
