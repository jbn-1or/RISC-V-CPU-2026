本次审查以 [README-EN.md](../README-EN.md) 为唯一要求来源，检查对象是 2026-10-29 的实际工作区，包含尚未提交的 `core_ooo.sv` 修改。其他项目文档仅作为实现及实验记录，不作为额外要求。

结论：代码审查和现有验证支持当前默认 CPU 满足 README 可核验的技术要求，并同时达到 Tier 3 的面积、IPC、频率门槛；未发现需要据此判定技术不合规的实现问题。完整项目交付状态仍有无法从仓库确认的部分，不能把技术达标直接表述为全部课程要求均已完成。

本次从当前 RTL 重新构建，官方正确性 **19/19**（含 π，MAX_CYCLES=20000000）、性能 **6/6**、ISA 自检 **5307 项 × 三种延迟**、延迟边界 **8/8**、六个定向单测均通过。π 实测为 **10100155 周期**。六个单测为 `tb_axi_write`、`tb_issue_width`、`tb_be_link`、`tb_rob_recovery`、`tb_lsq_recovery`、`tb_dcache_recovery`。

| README 要求 | 核对结果与证据 |
| --- | --- |
| RV32I 与全部八条 M 指令 | `frontend/decode.sv`、`backend/alu.sv`、`bru.sv`、`mul.sv`、`div.sv` 覆盖所需运算；本次重新执行 5307 项自检，在内存延迟 1/10/50 下均通过，包含移位、符号边界、除零和有符号除法溢出。 |
| 自然对齐 LB/LBU/LH/LHU/LW/SB/SH/SW | `memory/load_store_queue.sv` 实现 byte lane、store 数据移位及 load 符号/零扩展；ISA 自检覆盖全部字节通道、两个半字位置和 RAM 高地址。README 豁免的非对齐访问、CSR/FENCE/ECALL/EBREAK 不增加为验收项。 |
| 实际乱序执行 | `backend/iq.sv` 按操作数就绪与执行单元空闲选择指令；本次 `tb_issue_width` 验证年轻独立指令越过阻塞的老指令执行，并检查实际双发射。 |
| 严格按序提交 | `backend/rob.sv:135` 从 ROB head 提交，第二条依赖第一条可提交；`load_store_queue.sv:267` 仅允许退休且数据就绪的 store 排空。本次后端、ROB、LSQ、D$ 恢复单测均通过。 |
| 发射宽度、ROB/PRF/IQ、cache 容量及相联度参数化 | 参数定义见 `cpu_pkg.sv:8`，使用点覆盖选择、存储数组、指针/标签位宽及缓存索引；ISSUE_WIDTH 支持 1/2，ASSOC 支持 1/2。历史八组参数实验在 `report.md` 中明确标注所属版本；本次没有把它们当作当前 RTL 的重新回归结果。 |
| 退出 word store 至 0x80000000，WSTRB=0xf，WDATA 为返回码 | SW 生成四字节掩码，非 RAM 地址绕过 D$，AXI 保留数据与掩码；未修改的官方仿真器仅在对应 B 响应握手时结束。本次 19 个正确性及六个性能用例均按参考答案正确退出。 |
| 256 MiB 小端 RAM，未加载内容为零 | 完整地址保留至 AXI，RAM 范围由未修改的官方从机提供；ISA 自检包含 0x0fffffc0 附近及未初始化字节检查。 |
| student_top 与精确 AXI4-Lite 接口、相对路径 filelist | `student_top.sv` 端口名称、方向和位宽与 README 相符；20 个生产 RTL 源文件全部列入相对路径 filelist；本次从实际工作区重新编译成功。 |
| AXI 地址四字节对齐、握手正确 | I$/D$ refill 地址低两位为零，store 出口显式对齐；AW/W 分别跟踪握手。本次 `tb_axi_write` 的 256 次写入验证独立 AW/W 背压、停顿时载荷稳定及有序 B 标签，全部通过。 |
| sram_fakeram 同步 RAM 与字节写使能，SRAM 纳入面积 | I$ 使用两个同步 RAM bank；D$ 使用带 WRITE_GRANULARITY=8 的 RAM bank。综合产物包含两个 256×32 及 32 个 512×8 宏；SRAM 面积为 6191.736410 µm²，已计入总面积。 |
| 参数敏感性与架构探索报告 | [report.md](report.md) 含八组参数变化及 IPC，并描述窗口、cache、旁路、分支恢复等设计取舍，满足 README 指定的两类报告内容；是否正式提交无法仅由文件存在确认。 |

本次性能实测及对应综合指标如下。面积和频率复核的是 2026-10-25 已有 opt 综合产物，本次没有重新运行综合；当前 20 个生产 RTL 与该综合冻结输入逐文件一致，报告中全部输入（包括 SRAM 模型）的 SHA256 校验通过。没有混用不同配置的 IPC、面积和频率。

| 指标 | 当前结果 | README Tier 3 要求 | 结果 |
| --- | ---: | ---: | --- |
| 总面积，含 SRAM | 29782.584650 µm² | ≤36000 µm² | 满足 |
| IPC，六项 perf 几何平均，LATENCY=10 | 1.101955112159 | ≥1.0985 | 满足 |
| 估计最高频率 | 360.309641 MHz | ≥300 MHz | 满足 |

按表格对应 Tier 3 的 100 分技术档位；未到 400/500 MHz，因此没有 +2/+4 频率加分。2 ns 综合目标下负 setup slack 表示未达到 500 MHz，不意味着不满足 README 的 300 MHz 门槛。这里的频率是官方综合/STA 流程的估计值。

需要保留的边界：

- 默认百万周期上限下，`make test Case=correctness_pi` 本次实测超时。README 明确允许提高 MAX_CYCLES，未将百万周期定义为独立评分门槛；完整正确性测试应使用 `MAX_CYCLES=20000000`。不能声称默认 `make test` 即可全过；在线评测的实际周期限制由独立配置决定，本次没有访问该配置。
- [development-log-2026-10-24.md](development-log-2026-10-24.md) 明确是开发摘要，并非全部历史交互日志。README 要求 Code Review 检查 LLM 交互日志；仓库内不能确认日志已备齐或另行提交，也不能确认团队人数、期中检查、最终提交和答辩状态。
- 本次没有重跑完整参数变体、门级仿真或整机形式化证明；历史版本的这些检查不冒充当前版本的检查。有限仿真与代码审查提供合规证据，不构成对任意程序正确性的形式化证明。
- 构建存在 Verilator 位宽、未使用信号等警告，构建成功；ROB 平衡树数组的 UNOPTFLAT 提示对应节点到子节点的无环树，不能直接解读为已证实的组合环。README 没有零 lint 警告要求。

本次证据位于 `build/readme_audit_20261029/`：`source_audit.json`、`tier3_audit.json`、`build.log`、`correctness.log`、`perf.log`、`isa/isa_results.json`、`latency.log`、`default_pi.log` 及单测日志。`tools/check_tier3.py` 是仓库自有的审计辅助工具，判定门槛取自 README，不把该脚本本身当作官方要求。

README、Makefile、config.mk、scripts 与本地缓存的 `upstream/main`（302f0cf）逐文件无差异；testcases 子模块为 29f9807，工作区干净。本次没有联网刷新上游，因此该比较只说明与仓库内现有官方基线一致。

复现主要检查：

```sh
make build BUILD=build/readme_audit_20261029/sim JOBS=4
make test SIM=build/readme_audit_20261029/sim/sim MAX_CYCLES=20000000 LATENCY=10
make perf SIM=build/readme_audit_20261029/sim/sim LATENCY=10
python3 tools/run_isa.py --sim build/readme_audit_20261029/sim/sim --out build/readme_audit_20261029/isa
python3 tools/run_latency.py --sim build/readme_audit_20261029/sim/sim --log build/readme_audit_20261029/latency.log
python3 tools/check_tier3.py --synth build/frequency_simple_20261025/flush_payload/synth/opt --perf-log build/readme_audit_20261029/perf.log
```
