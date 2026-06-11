# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrConv.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrConv.td`
Defines scalar conversion, extension, truncation, promotion/demotion, reinterpretation, and saturating FP-to-int instructions. Important symbols are feature-gated sign-extension ops under `HasSignExt`, saturating conversions under `HasNontrappingFPToInt`, and fallback codegen-only pseudos (`FP_TO_{S,U}INT_*`) with `usesCustomInserter` when the hardware/target feature is absent. It integrates with SelectionDAG via direct `Pat` mappings for `trunc`, `sext`, `zext`, `fp_to_*`, `sint_to_fp`, `uint_to_fp`, and `bitconvert`. Main risk/study note: trapping conversions are marked `hasSideEffects` because wasm traps on overflow/invalid, and the backend deliberately chooses zero-extension for `anyext`, which is a backend policy choice worth remembering when tracing “don’t care” IR semantics.
