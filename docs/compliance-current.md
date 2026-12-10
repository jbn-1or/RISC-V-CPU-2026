**当前技术要求复查（2026-10-25）：恢复载荷改写后满足官方 Tier 3 及用户面积/IPC 标准，并提高频率。** 唯一官方要求来源为 [README-EN.md](../README-EN.md)。当前同一组 RTL 的总面积 **29782.584650 µm²**、频率 **360.309641 MHz**、IPC **1.101955112159**，通过面积 <36000、IPC >1.1，频率较本轮 346.414073 MHz 基线提升 4.01%。

| 要求 | 当前依据 |
| --- | --- |
| RV32I、八条 M 指令、自然对齐整数访存 | 本轮官方正确性 19/19、5307 项 ISA 自检 × 三种延迟通过；README 豁免项不增加要求 |
| 乱序执行、严格按序提交 | IQ/ROB/store 退休规则保留；相关单测、错误路径及随机回归通过 |
| 发射宽度、ROB/PRF/IQ、cache 容量与相联度参数化 | 参数通路保留；八组完整变体为历史敏感性实验，本轮不改参数或容量 |
| 退出 MMIO word store、WSTRB=0xf、返回值匹配 | 未修改官方从机，19 个正确性及六个性能用例均正确退出 |
| student_top、相对 filelist、AXI 握手和对齐 | 接口和地址通路保持；正式构建及后端/恢复单测通过 |
| 官方 sram_fakeram，SRAM 计入面积 | 新综合保留完整 payload 和 SRAM 宏；地址驱动及 BP 恢复连接审计通过 |
| 参数敏感性与架构探索报告 | [report.md](report.md) 记录实验所属版本及本轮可读性取舍 |
| 官方 scripts、库、约束及测试 | 保持；与本地 upstream/main 比较框架和测试无差异 |

本轮最终只修改 core_ooo 的恢复载荷寄存器更新。PC/ROB 在无效周期也更新，只有 valid 有效时被消费；没有新增模块、寄存器、参数或流水级。25 个官方用例周期保持不变，额外通过三个相关单测、8 项延迟边界、72 组随机流及恢复 token 契约归纳检查。此前 rename/访存简化和参数变体模块等价属于历史阶段。

证据为 `build/frequency_simple_20261025/flush_payload/verification.json`，详情见 [frequency-simple-2026-10-25.md](frequency-simple-2026-10-25.md) 和 [validation.md](validation.md)。本轮未重跑门级或八组完整参数变体。π 仍需提高默认周期上限；团队、提交、Code Review 和完整 LLM 日志的交付状态不能仅由仓库确认。
