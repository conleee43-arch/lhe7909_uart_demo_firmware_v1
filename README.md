# LHE7909 UART Demo Firmware

STM32H750VBTx + Legend Semi LHE7909（8 通道 24 位同步采样 Δ-Σ ADC，EEG/ECG 前端）演示固件，Keil MDK 工程。

- 工程文件：`MDK-ARM/LHE7909_demo.uvprojx`（Target：LHE7909_demo，器件 STM32H750VBTx）
- 默认配置：500 SPS（CONFIG1=0x15）、8 通道增益 6（CHnSET=0x00）、内部 2.4 V 基准（CONFIG3=0x8C，BIASREF 内部中点、偏置缓冲使能）、直流导联脱落检测
- 数据输出：USART2 二进制帧（`ECG_UART_BIN_MODE=1`），37 字节数据帧（8 通道 float mV）+ 6 字节 LOFF 状态帧；上位机命令帧 `[AA CC cmd data sum 0D]`
- 驱动：`Core/Src/LHE7909.c`、`Core/Inc/LHE7909.h`（SPI Mode 1，DRDY 中断 + RDATA 单次读）

## 目录说明（精简版）

本仓库为精简可编译树：保留 Core、MDK-ARM 工程及工程实际引用的 STM32H7 HAL 源文件/头文件、CMSIS 核心头文件与 STM32H750 器件头文件；未包含完整 CubeMX Drivers 包中的 DSP/NN/RTOS 库、其他 STM32H7 型号头文件等与本工程无关的内容。

## 已知问题

2026-12-21 对照 LHE7909 数据手册 Rev.A 的寄存器核对结论见 `docs/register-review-reva.md`，要点：导联脱落激励电流按当前配置为 0 nA、mV 换算未除 PGA 增益、上电 tPOR 裕量不足。修复前请先读该文档。
