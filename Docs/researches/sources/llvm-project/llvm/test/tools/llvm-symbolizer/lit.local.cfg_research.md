# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/lit.local.cfg

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/lit.local.cfg`
Purpose: local lit configuration for this test directory. Important configuration is `llvm_config.use_lld(required=False)` and conditional insertion of the `lld` feature. Integration role is gating tests like wasm/link-based cases on linker availability. Risk is minimal; only feature-name drift or environment detection changes would affect it.
