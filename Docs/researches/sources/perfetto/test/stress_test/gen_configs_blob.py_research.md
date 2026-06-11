# Research: sources/perfetto/test/stress_test/gen_configs_blob.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/gen_configs_blob.py`
- Purpose: build helper that proto-encodes `.cfg` files and emits a hermetic C++ header embedding each config as a byte array.
- Important symbols: `find_protoc`, `main`, generated `StressTestConfigBlob` struct and `kStressTestConfigs[]`. It runs `protoc --encode=perfetto.protos.StressTestConfig`.
- Dependencies/integration: invoked from GN action; depends on the stress-test config proto schema under `protos/perfetto/config/stress_test_config.proto`.
- Risks/study notes: uses plain `dict` insertion order for emitted configs, which is fine in modern Python but historically implicit. It does little error handling beyond assertions and `check_output`, so build failures surface hard.
