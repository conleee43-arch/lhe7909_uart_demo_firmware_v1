# LHE7909 Rev.A 手册核新固件寄存器配置

日期：2026-12-21
手册：`workspace/user/files/LHE7909_Datasheet_CN_Rev.A.pdf`（59 页，内页版本历史止于 Rev.A 2025-04-08）
固件：`~/workspace/lhe7909_uart_demo_firmware_v1/unpacked/`（Core/Src/LHE7909.c、Core/Inc/LHE7909.h、Core/Src/main.c）
口径：纸面逐项核对，未上板验证。寄存器地址/位定义以手册 §9.6 表 19 及 §9.6.1 各节为准。

## 结论

寄存器地址、命令码、初始化写入值的位语义与 Rev.A 手册基本对齐，这版固件与手册同属 BIAS/MISC 命名体系（0Dh/0Eh=BIAS_SENSP/N、15h/16h=MISC1/2），不存在旧版那种 RLD/WCT 与手册的体系分歧。需要处理的问题集中在导联脱落激励电流为零、mV 换算未除增益、上电时序裕量、未文档化寄存器访问四处，见下。

## 初始化写入逐项（LHE7909_init，main 以 LHE7909_DR_500 调用）

| 寄存器 | 地址 | 写入 | 手册语义 | 判定 |
|---|---|---|---|---|
| USERKEY | 182h | 0xAC（WTREG 帧 A1 82 00 AC） | §9.6.1.20 写 0xAC 解锁；WTREG opcode 按 §9.5.3.13 为 101r_rrrr | 对。注：手册表 18 把 WTREG opcode 误写为 010r_rrrr（与 WREG 相同），固件跟正文 101r，正确 |
| ID | 00h | 只读打印 | DEV_ID[7:5]=101，NU_CH[1:0]：00=8 通道，8 通道版期望读回 0xA0 | 地址对；但读回不校验，`x1=0xe0;` 是死代码 |
| CONFIG1 | 01h | 0x15 | DR[2:0]=101→500SPS，bit4 保留只读 1 写 1，DAISY_EN=0，CLK_EN=0 | 对。头文件 DR 表（0x10~0x17）与手册表 21 一致 |
| CONFIG2 | 02h | 0xC8 | 复位默认值：INT_CAL=0 外部测试源，CAL_AMP=0（1×），CAL_FREQ=00 | 对，注释 "default" 属实。Rev.A 的 CAL_AMP 描述为 Rev.B 修改前版本 |
| CONFIG3 | 03h | 0x8C | PD_REFBUF=1 使能内部基准缓冲，ILEAD_EN=0，VREF_4V=0→2.4V，BIAS_MEAS=0，BIASREF_INT=1 内部中点，PD_BIAS=1 使能偏置缓冲，BIAS_LOFF_SENS=0 | 对，注释与 VrefVolt=2400 一致 |
| LOFF | 04h | 0xE3 | COMP_TH=111→70%/30%，bit4 保留写 0，ILEAD_OFF[3:2]=00，FLEAD_OFF=11 直流导联脱落 | 阈值/模式对；**激励电流为零，见问题 1** |
| CH1~CH8SET | 05h~0Ch | 0x00 | PD=0 正常，GAIN=000→6，保留位 0，MUX=000 正常电极输入 | 对，chX_gain=6 影子正确；**换算未除增益，见问题 2** |
| BIAS_SENSP/N | 0Dh/0Eh | 0x06 / 0x06 | CH2、CH3 的 P/N 端选入偏置驱动求和 | 编码对，选哪几路取决于电极蒙太奇，非手册问题 |
| LOFF_SENSP/N | 0Fh/10h | 0xFF / 0xFF | 8 通道 P/N 全部使能导联脱落检测 | 对 |
| LOFF_FLIP | 11h | 0x00 | 不翻转 | 对 |
| LOFF_STATP/N | 12h/13h | 只读 | 只读状态 | 对 |
| GPIO | 14h | 只读 | 复位 0x0F，4 脚均为输入 | 固件不写，无误；手册要求 GPIO 输入不得浮空、不用时接 DGND，属板级确认项 |
| MISC1/MISC2 | 15h/16h | 不写 | 保留，总是写 0 | 对，头文件地址与手册一致 |
| CONFIG4 | 17h | 0x03 | SINGLE_SHOT=0 连续转换，PD_LOFF_COMP=1 使能导联脱落比较器（该位 1=使能，命名反直觉），保留 bit0 写 1 | 对，注释属实 |
| LOFF_CFG | 82h | 只读 | 复位 04h，ILEAD_BST_EN=0 电流不倍增，UserKey 保护 | 只读无误；手册此节自相矛盾（表 19 bit2=1、§9.6.1.18 图 bit0 标 R/W-1h、保留位注"总是写1h"），回读期望按复位值 0x04 |
| LOFF_FREQ | 83h | 只读 | 复位 00h，AC_FREQ=500Hz，UserKey 保护 | 只读无误；FLEAD_OFF=11 直流模式下此寄存器不起作用 |

命令码（WAKEUP 02h / STANDBY 04h / RESET 06h / START 08h / STOP 0Ah / RDATAC 10h / SDATAC 11h / RDATA 12h / RREG 20h / WREG 40h）与手册表 18 一致；RREG/WREG 第二字节 0x00（读/写 1 个）正确；字节间 5µs 延时满足 tSDECODE（4tCLK，2.048MHz 时 1.96µs）。SPI 配置 CPOL=低、CPHA=第二边沿（Mode 1）与手册 §9.5.2.2 边沿约定一致（主机上升沿改 DIN、器件下降沿锁存；DOUT 上升沿出、主机下降沿采）。START 脚拉低 + START 命令、DAISY_IN 拉低，均合手册。

## 问题清单

1. **导联脱落激励电流为零（功能性）**：LOFF=0xE3 的 ILEAD_OFF[3:2]=00，配合 CONFIG3.ILEAD_EN=0、LOFF_CFG.ILEAD_BST_EN=0（复位值，固件未写），按手册表 24 电流为 **0.0nA**。比较器已使能（CONFIG4=0x03）、SENSP/N 全开，但没有激励电流，直流导联脱落检测实际测不到脱落。要启用须改 ILEAD_OFF（如 01→2.5nA）或置 ILEAD_EN=1（00 档→10nA），具体档位按电极阻抗定。此结论按 Rev.A 手册表 24；芯片实际行为上板可验（断开一极看 LOFF_STATP/N 是否翻转）。
2. **mV 换算未除 PGA 增益（数据口径）**：`ADC_DataToMiniVolt()`（LHE7909.c:431）实际执行 `mv = data*2.0*VrefVolt/(1<<24)`，除增益的正确式被注释掉。增益影子 chX_gain 维护了（初始化 6、上位机改增益时同步），但换算不用它。结果上位机收到的 mV 是 PGA 输出口径，输入端等效值要再除以增益（默认 6 倍偏差）。
3. **上电时序裕量不足**：初始化 `HAL_Delay(35)` 后发 RESET。手册表 39 tPOR 典型 32ms、推荐 100ms，35ms 只比典型值多 3ms。RESET 命令后手册要求等 18tCLK 再发命令（§9.4.2/§9.5.3.4），固件紧接着发 SDATAC，无显式等待（靠函数开销，2.048MHz 时 18tCLK≈8.8µs，大概率被盖住但无保证）。CONFIG3 使能内部基准后无建立等待，手册内部基准启动时间 150ms，START 后最初约 150ms 的数据基准未稳。
4. **未文档化寄存器访问**：头文件定义了 0x40~0x54 的 ACLO 扩展块（DIG_ACLOFF_ENABLE、LOFF_UTH/LTH、LOFF_DAT_CHn），Rev.A 手册高地址寄存器只有 82h/83h/182h，无此块。`LHE7909_read_config()` 会读 0x40 并上报上位机；上位机写寄存器命令对任意 addr≥0x40 走 WTREG，可写未文档化地址。USERKEY 的 0x182 因 addr 为 uint8_t 反而不可达，解锁后无法重新上锁。
5. **回读不校验**：初始化每个寄存器写后回读只 printf，不比对。ID 不断言（期望 0xA0），写失败无任何出口。二进制模式（ECG_UART_BIN_MODE=1）下这些 printf 仍走同一 USART2，启动时会往二进制流里插文本，上位机靠帧头重同步。
6. **上位机命令无范围校验**：`LHE7909_set_dr()` 直接把上位机给的字节写 CONFIG1，可改 DAISY_EN/CLK_EN、把保留 bit4 写 0；写寄存器命令可写 ID/LOFF_STAT/MISC 等只读/保留寄存器。影子状态仅同步 CONFIG3 的 VREF_4V 与 CHn 增益，经写寄存器命令改 CONFIG1 采样率不回告。

## 未覆盖功能（交用户定，不判不用）

- OFFSET_CAL（1Ah）、SLEEP/SLEEP_EXIT（1Dh/1Eh）命令固件未实现。
- 内部测试信号（CONFIG2 INT_CAL + CHnSET MUX=101）、输入短路噪声测量（MUX=001）、温度传感器（MUX=100）、BIAS_MEAS 偏置回读（CONFIG3 bit4 + MUX=010）均可经上位机写寄存器命令临时配置，固件无专用流程。
- LOFF_CFG 电流倍增、LOFF_FREQ 交流导联脱落（FLEAD_OFF=01）未启用，当前为直流模式。

## 只能上板回答的剩余项

- ID 实际读回值（期望 0xA0，确认 DEV_ID 与通道数编码）。
- LOFF 激励电流为零时断极 LOFF_STATP/N 是否翻转（验问题 1 是手册口径还是芯片实际）。
- LOFF_CFG 回读值（期望 0x04，验手册该节矛盾以哪处为准）。
- 已知幅值输入核 mV 标定（验问题 2 的 6 倍偏差）。
- 冷上电多次重启看 35ms tPOR 是否偶发配置失败。
