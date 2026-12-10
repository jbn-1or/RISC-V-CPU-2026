**低复杂度提频探索（2026-10-25）**

最终只修改 `verilog/backend/core_ooo.sv` 中的恢复寄存器更新方式。面积 **29782.584650 µm²**、频率 **360.309641 MHz**、IPC **1.101955112159**，同一组源码同时满足面积 <36000 和 IPC >1.1。相对提交 9a925c3 的 346.414073 MHz 基线，频率提升 **4.01%**，面积减少约 **42.238 µm²**。生产代码总行数不变，非空非注释代码减少两行；未增加模块、状态、流水级或硬件参数。

| 方案 | 总面积，含 SRAM，µm² | 频率，MHz | IPC 几何平均 |
| --- | ---: | ---: | ---: |
| 基线 9a925c3 | 29824.823 | 346.414 | 1.101955112 |
| 仅局部化 SRAM 写使能 | 29884.659 | 336.731 | 1.101955112 |
| 提前比较 store tag | 29758.878 | 345.829 | 1.101955112 |
| 上述两项组合 | 29584.690 | 344.781 | 1.101955112 |
| 局部化 SRAM 写使能及地址 | 29897.679 | 348.655 | 1.101955112 |
| 恢复 PC/ROB 载荷每拍更新（采用） | 29782.585 | 360.310 | 1.101955112 |

所有方案均使用相同官方 opt 综合流程、2 ns 目标、ASAP7 库、默认驱动及负载、SRAM 成本/时序模型，性能使用 LATENCY=10。没有组合不同配置的指标。四个 D$ 候选均未合入生产 RTL：前三个未提频，局部地址/写使能版本仅提高约 0.65%，低于最终方案。

**为何先检查 D$，最后修改分支恢复**

基线关键路径到达 D$ SRAM 使能端，公共地址及写控制驱动全部 byte-lane 宏。按 bank 局部化控制、提前比较 store tag 都能改变这条路径，但新关键路径转到后端的分支恢复寄存器。综合结果表明，局部路径变短不保证整个 CPU 的 Fmax 提高，因此保留各候选实测结果。

原先只有 `b_i && b_mispred` 时才更新 `flush_r.pc/rob`，其余周期保持旧载荷。载荷只有在 valid 有效时才被使用，这个保持逻辑没有架构意义，却把较晚产生的误预测判断引入寄存器数据路径。

现在 `flush_r.valid <= b_i && b_mispred`，PC/ROB 每拍记录本拍解析的目标与编号。复位规则保持，真正有效的恢复 token、恢复周期及年轻指令的 kill 规则保持；无效周期 PC/ROB 可以变化。已逐处核查 ROB/IQ/LSQ/D$ 的 kill 及前端 PC 选择，所有状态影响都受 valid 限定。

**验证范围**

五个候选各自通过官方正确性 19/19（含 π）、性能 6/6 和 5307 项 ISA 自检 × 延迟 1/10/50。与基线的 25 个官方用例结果和周期逐项一致。

最终方案额外通过：

- 8 项延迟边界测试。
- 后端联调、IFB 恢复、ROB 恢复三个相关单测。
- 种子 202610288–202610311 × 三种延迟的 72 组随机混合流。
- 复位后的恢复 token 契约归纳检查：valid 始终相等，valid 为一时 PC/ROB 相等；不要求无效载荷相等。
- 新综合网表的 IFB/IQ/写回载荷展开、SRAM 宏数量与地址驱动、BP 恢复连接及输入哈希审计。

契约证明只覆盖修改的恢复寄存器逻辑，不是整个 core 或 CPU 的形式化等价证明。本轮未重跑门级仿真或八个完整参数变体。D$ 边界证明及相关测试属于未合入的探索版本，没有据此扩大当前方案的证明范围。π 仍需超过默认百万周期的仿真上限，完整正确性使用 MAX_CYCLES=20000000。

**证据与复现**

证据根目录：`build/frequency_simple_20261025/`。`candidates.json` 列出五组指标，`selection.json` 记录采用方案；每个方案保留冻结 RTL、独立补丁、性能/正确性/ISA 日志和综合报告。最终汇总为 `flush_payload/verification.json`，恢复 token 证明位于 `recovery_proof/`。当前生产 RTL 与所选综合输入逐文件匹配。

```sh
make build BUILD=build/frequency_check/sim JOBS=4
make test SIM=build/frequency_check/sim/sim MAX_CYCLES=20000000 LATENCY=10
make perf SIM=build/frequency_check/sim/sim LATENCY=10 > build/frequency_check/perf.log
python3 tools/run_isa.py --sim build/frequency_check/sim/sim --out build/frequency_check/isa
python3 tools/run_latency.py --sim build/frequency_check/sim/sim --log build/frequency_check/latency.log
make synth SYNTH_OUT=build/frequency_check/synth
python3 tools/check_tier3.py --synth build/frequency_check/synth/opt --perf-log build/frequency_check/perf.log
```

官方 `check_tier3.py` 的 IPC 门槛是 1.0985；本轮汇总另行严格检查 IPC >1.1、面积 <36000、频率高于基线。
