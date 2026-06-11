# Research: sources/llvm-project/llvm/test/TableGen/VarLenEncoderHwModes.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/VarLenEncoderHwModes.td`
VarLen emitter test for mode-dependent encodings. `foo`, `bar`, and `baz` use `EncodingByHwMode` and `InstructionEncoding` records across `ModeA`/`ModeB`, verifying per-mode bit tables, dispatch switches, and unreachable handling for undefined modes. Risk covered is incorrect mode selection in emitted encoders.
