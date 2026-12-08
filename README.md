<div align="center">

# G1Runtime

**Evidence-Native Adaptive Embodied Runtime**

One Mission. Adaptive Execution. Verifiable Evidence.

[简体中文](README.zh-CN.md) · [Quickstart](#quickstart) · [Evidence](#latest-bounded-qualification) · [Documentation](docs/README.md)

</div>

---

## 🎯 Research

G1Runtime studies how an embodied agent can compose existing skills into missions, detect strict failure, stop dependent tasks, and authorize bounded continuation using inspectable evidence. Unitree G1 in MuJoCo is the research testbed.

It is the **execution layer** an external planner could drive, not an implemented online LLM loop, multi-agent runtime or hardware safety system. The learned locomotion policy is official and pretrained; no new PPO training is claimed.

<a id="architecture"></a>
## 🧠 Architecture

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

Graph blocking does not stop robot motion. Halt is a separate opted-in experimental path, and an eligible post-Halt state does not itself authorize dispatch. The original failed mission remains failed even if a distinct new mission succeeds.

[Source map](src/g1swarm/README.md) · [Mission contracts](src/g1swarm/mission/README.md) · [Research protocol](docs/experiment-protocol.md)

<a id="quickstart"></a>
## 🚀 Quickstart

The mock demo uses a scripted session, with no physics, model assets or API keys. It demonstrates success, skill failure with dependent blocking, and a strict envelope violation.

```bash
git clone https://github.com/Anhao1314/G1Runtime.git
cd G1Runtime
python -m pip install numpy pyyaml lark
python demos/mock_mission.py
```

Focused no-physics checks (Node.js for the Console test):

```bash
python -m pip install pytest
python -m pytest tests/test_m2_physical_halt_runtime.py tests/test_mission_runtime.py -q -k "not live_session_runs_a_stop_mission and not live_session_runs_a_grounded_walk"
node --test console/web/data.test.js
```

The Research Console serves retained, source-bound replay, not live physics:

```powershell
py -3.11 console/server.py --data experiments/research_console/m2_post_failure_halt_001 --port 8765
```

Open [localhost:8765](http://127.0.0.1:8765/). See [Console guide](console/README.md). For physical reproduction use the separate [environment guide](docs/ENVIRONMENT.md).

<a id="what-runs-today"></a>
<a id="latest-bounded-qualification"></a>
## 🔬 Evidence & evaluation

Historical retained simulation results, not a new run. Publication and Research Ops selection are separate.

| Study | Recorded result | Boundary |
| --- | --- | --- |
| Phase 2.0 | 20/20 reviewed Oracle IR missions; 15 negative missions rejected before physics | Structured input only |
| [M2.0](experiments/m2/closed_loop_mission_001/report.md) | Strict Walk failure blocks two dependents; normal control 3/3 | Graph blocking, not physical Halt |
| [M2.1](experiments/m2/post_failure_halt_integration_001/report.md) | Speed 0.451 → 0.056 m/s in 1.342 s | One seen seed-0 failure state |
| [M2.2](experiments/m2/adaptive_mission_lifecycle_001/report.md) · [M2.3b](experiments/m2/trusted_handoff_qualification_001/report.md) | Distinct new mission 3/3 after eligible Halt and matching TEST_ONLY grant | Trusted serial in-process authority; denial controls execute zero additional physics |
| [M2.4](ops/decisions/m24-main-publication.json) | INCONCLUSIVE; seven fixed seed-0 cells, integrity PASS | Push arms never entered the failure/Halt path |
| [M2.5A](experiments/m2/post_halt_hold_publication_001/report.md) | Accepted-main bounded PASS; two seen failure/Halt states + one normal Stop control, 2 s Hold each | One attempt per cell; no generalization |
| [ROS R0/R1](ops/decisions/ros-observation-main-publication.json) | Accepted bounded offline replay with real ROS 2 processes in CI | Not live ROS streaming or hardware control |

M2.5A max 1 s rolling means: **0.09960 / 0.09944 / 0.07835 m/s**; all 3,000 evaluated windows met the 0.1 m/s criterion. Instantaneous peaks exceeded 0.1 m/s. Bounded Hold is not immobility, a hardware emergency stop or a generalized safety guarantee.

The [current status](docs/CURRENT_STATUS.md) distinguishes these publications from the still-selected M2.3b baseline. [Research record](docs/EVIDENCE_INDEX.md).

<a id="current-gates"></a>
## 🛡️ Boundaries

- Jev offline risk role: not supported (7 false-safe decisions among 11 strict violations); no online authority.
- Language Runtime / D011 remains blocked; Oracle IR and offline compiler experiments are not live natural-language dispatch.
- Residual recovery vocabulary not ready; multi-swarm runtime, production principal authority, concurrent durable replay protection and hardware operation not established.
- M2.4 remains INCONCLUSIVE; M2.5A does not supersede it or authorize new acquisition.

[Roadmap (direction, not current status)](docs/roadmap.md) · [Negative results](docs/lab-notebook/negative-results.md) · [Integrity incidents](docs/lab-notebook/integrity-incidents.md)

<a id="repository-map"></a>
## 📂 Repository

| Path | Responsibility |
| --- | --- |
| [src/g1swarm](src/g1swarm/README.md) | Mission execution, skill/control/simulation, research mechanisms |
| [configs](configs/README.md) | Robot, skill, task, mission and experiment configuration |
| [experiments](docs/EVIDENCE_INDEX.md) · [reports](reports/README.md) | Frozen protocols, traces, receipts, negative results and independent audits |
| [console](console/README.md) · [demos](demos/README.md) | Read-only replay and scripted example |
| [ops](ops/README.md) · [scripts](scripts/README.md) | Research selection, publication and reproducible entry points |
| [tests](docs/VERIFICATION.md) · [docs](docs/README.md) | Verification, research notes and documentation |

Repository display name changed; distribution name `g1-mission-runtime` and import package `g1swarm` remain unchanged. Historical links and evidence hashes are retained.

<a id="evidence-rule"></a>
## 🧭 Research discipline

Protocol → source and asset hashes → execution → raw evidence → measured outcome → audit → claim.

Keep failed runs, technical failures, and missing coverage distinct. No new physics, training, provider calls or experiment selection is authorized by documentation changes.

<a id="development-environment"></a>
[Environment](docs/ENVIRONMENT.md) · [Agent execution contract](AGENTS.md) · [CI](https://github.com/Anhao1314/G1Runtime/actions) · [Apache-2.0](LICENSE)

**Reason broadly. Act narrowly. Verify proportionally. Stop decisively.**
