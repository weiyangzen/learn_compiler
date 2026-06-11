# Research: sources/perfetto/test/stress_test/configs/BUILD.gn

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/configs/BUILD.gn`
- Purpose: build action that compiles textproto-like stress configs into a generated C++ header of embedded blobs.
- Important configuration: `action("configs")`, `sources` list controls manifest/order of embedded configs, `script = "../gen_configs_blob.py"`, output `stress_test_config_blobs.h`, exported include path via `public_configs`.
- Dependencies/integration: uses host `protoc` from `../../../gn:protoc($host_toolchain)` and feeds all listed `.cfg` files to the Python bundler.
- Risks/study notes: host-toolchain and Windows `.exe` handling are explicit. Because the header is generated from the `sources` list, config presence/order in the runner is build-file driven.
