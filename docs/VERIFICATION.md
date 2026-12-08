# Verification map

[Tests inventory](../tests/README.md) · [CI](../.github/workflows/tests.yml) · [ROS workflow](../.github/workflows/ros-observation-r1.yml).

No-physics CI runs the mock mission demo, focused tests for mission runtime, IR, graph, validator, metrics and physical-Halt runtime using fixtures, plus Console data tests. It excludes the two live-session physics cases; it does not prove hardware behavior.

| Area | Entry |
| --- | --- |
| Mission | [IR](../tests/test_mission_ir.py) · [Validator](../tests/test_mission_validator.py) · [Runtime](../tests/test_mission_runtime.py) |
| Lifecycle and Halt | [Halt](../tests/test_m2_physical_halt_runtime.py) · [Lifecycle](../tests/test_m2_mission_lifecycle.py) · [Trusted handoff](../tests/test_m23_trusted_handoff.py) |
| ROS observation | [Core](../tests/test_ros_observation_core.py) · [ROS adapter](../tests/test_ros_observation_ros2_adapter.py) |

Use proportionate checks under [Agent contract](../AGENTS.md). A documentation change does not justify new physical acquisition. Record actual CI and missing checks separately from science.
