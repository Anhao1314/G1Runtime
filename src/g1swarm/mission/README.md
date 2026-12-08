# Mission execution

[IR](ir.py) → [Validator](validator.py) → [Grounding](grounding.py) → [Task graph](task_graph.py) → [Runtime](runtime.py).

[Live session](live_session.py) owns simulated execution; [Lifecycle](lifecycle.py) and [Trusted handoff](trusted_handoff.py) implement bounded continuation; [Evidence](evidence.py) and [Benchmark](benchmark.py) record results.

Graph refusal is not physical stopping. TEST_ONLY authority is not production authority. See [Evidence index](../../../docs/EVIDENCE_INDEX.md) for accepted scopes.
