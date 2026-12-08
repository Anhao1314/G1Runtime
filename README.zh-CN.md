<div align="center">

# G1Runtime

**Evidence-Native Adaptive Embodied Runtime**

One Mission. Adaptive Execution. Verifiable Evidence.

让具身智能体在明确授权和证据约束下执行任务。

[English](README.md) · [快速开始](#quickstart) · [实验与证据](#latest-bounded-qualification) · [文档导航](docs/README.md)

</div>

---

## 🎯 研究目标

以 MuJoCo 中的 Unitree G1 为实验床，研究如何组合既有技能、发现严格任务失败、阻断依赖任务，并基于实际状态与授权执行独立的新任务。

这是具身 Agent 的**执行层**，而非已实现的在线 LLM、自主多 Agent 或真机安全系统。运动策略来自官方预训练模型，不宣称新 PPO 训练成果。

## 🧠 系统架构

```text
Reviewed Mission IR
        ↓
Validator → CapabilityGrounder → Task Graph
        ↓
MissionExecutor → closed SkillRouter → Stand / Walk / Turn / Stop
        ↓                                      ↓
Strict outcome evaluation ← MuJoCo state / pretrained policy
        ├─ CONTINUE
        └─ STOP_DEPENDENTS → opt-in physical Halt → assessment
                                      └─ eligible + TEST_ONLY grant → new mission
        ↓
Append-only event ledger → evidence / read-only Research Console
```

任务图阻断并不意味着机器人停止。物理 Halt 是独立的实验路径；停止后状态合格也不意味着获得新任务授权。新任务成功不能改写原任务失败。

[源码地图](src/g1swarm/README.md) · [任务契约](src/g1swarm/mission/README.md) · [实验协议](docs/experiment-protocol.md)

<a id="quickstart"></a>
## 🚀 快速开始

脚本化 Mock 演示不需要物理仿真、模型资产或 API key，覆盖成功、技能失败及依赖阻断、严格任务包络违规。

```bash
git clone https://github.com/Anhao1314/G1Runtime.git
cd G1Runtime
python -m pip install numpy pyyaml lark
python demos/mock_mission.py
```

无物理回归验证（前端测试需要 Node.js）：

```bash
python -m pip install pytest
python -m pytest tests/test_m2_physical_halt_runtime.py tests/test_mission_runtime.py -q -k "not live_session_runs_a_stop_mission and not live_session_runs_a_grounded_walk"
node --test console/web/data.test.js
```

Research Console 只回放已归档证据，不执行仿真：

```powershell
py -3.11 console/server.py --data experiments/research_console/m2_post_failure_halt_001 --port 8765
```

打开 [localhost:8765](http://127.0.0.1:8765/)。[控制台说明](console/README.md) · [物理实验环境](docs/ENVIRONMENT.md)。

<a id="latest-bounded-qualification"></a>
## 🔬 实验与证据

以下是已有仿真记录，并非本轮重测。成果已发布与 Research Ops 选择基线是不同状态。

| 研究阶段 | 已记录结果 | 边界 |
| --- | --- | --- |
| Phase 2.0 | 20/20 Oracle IR；15 个负例在仿真前拒绝 | 仅结构化输入 |
| [M2.0](experiments/m2/closed_loop_mission_001/report.md) | Walk 严格失败，阻断两个依赖节点；正常任务 3/3 | 非物理停止 |
| [M2.1](experiments/m2/post_failure_halt_integration_001/report.md) | 1.342 s 内速度 0.451 → 0.056 m/s | 单个已见 seed-0 失败状态 |
| [M2.2](experiments/m2/adaptive_mission_lifecycle_001/report.md) · [M2.3b](experiments/m2/trusted_handoff_qualification_001/report.md) | 合格 Halt + 匹配 TEST_ONLY 授权后新任务 3/3 | 可信串行进程内授权；拒绝不执行额外物理步 |
| [M2.4](ops/decisions/m24-main-publication.json) | 七个固定 seed-0 单元，完整性 PASS，科学结论 INCONCLUSIVE | 推力组未进入失败/Halt 路径 |
| [M2.5A](experiments/m2/post_halt_hold_publication_001/report.md) | 两个已见失败/Halt 状态 + 一个正常 Stop 对照；2 s Hold 有界 PASS，已发布 main | 每单元一次，无泛化证明 |
| [ROS R0/R1](ops/decisions/ros-observation-main-publication.json) | CI 中真实 ROS 2 进程的有界离线回放，已发布 main | 非实时 ROS 流或真机控制 |

M2.5A 的最大 1 s 滚动均速为 **0.09960 / 0.09944 / 0.07835 m/s**；3,000 个窗口均满足 0.1 m/s 判据。瞬时速度峰值仍超出 0.1 m/s。Hold 不等于静止、真机急停或通用安全保证。

[当前状态](docs/CURRENT_STATUS.md) 区分后续成果发布与仍被选择的 M2.3b 基线。[研究证据索引](docs/EVIDENCE_INDEX.md)。

## 🛡️ 研究边界

Jev 风险判断未通过（11 个严格违规中 7 个 false-safe），无在线权限；Language Runtime / D011 仍被阻塞；恢复词汇未准备好；Multi-Swarm、生产级权限、并发持久化防重放及真机安全均未建立。M2.4 仍为 INCONCLUSIVE，M2.5A 不改写其结论，也不授权新采集。

[研究路线](docs/roadmap.md) · [负结果](docs/lab-notebook/negative-results.md) · [完整性事件](docs/lab-notebook/integrity-incidents.md)。

## 📂 仓库导航

[源码](src/g1swarm/README.md) · [任务执行](src/g1swarm/mission/README.md) · [配置](configs/README.md) · [实验证据](docs/EVIDENCE_INDEX.md) · [研究报告](reports/README.md) · [控制台](console/README.md) · [演示](demos/README.md) · [Research Ops](ops/README.md) · [脚本](scripts/README.md) · [测试](docs/VERIFICATION.md) · [文档](docs/README.md)。

仓库品牌改为 G1Runtime，Python distribution `g1-mission-runtime` 与 import `g1swarm` 保留兼容，原始历史链接与证据哈希不变。

## 🧭 研究纪律

协议 → 源码与资产哈希 → 执行 → 原始证据 → 测量 → 审计 → 主张。

保留失败与缺失覆盖，不将技术故障混为科学失败，不由文档整理自动开启新训练或实验。

[环境](docs/ENVIRONMENT.md) · [Agent 协作规范](AGENTS.md) · [CI](https://github.com/Anhao1314/G1Runtime/actions) · [Apache-2.0](LICENSE)

**Reason broadly. Act narrowly. Verify proportionally. Stop decisively.**
