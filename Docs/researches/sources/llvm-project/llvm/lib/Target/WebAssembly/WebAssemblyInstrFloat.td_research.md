# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrFloat.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrFloat.td`
Implements scalar floating-point arithmetic, comparisons, and `select` using reusable multiclasses `UnaryFP`, `BinaryFP`, and `ComparisonFP`. Key instruction families are arithmetic (`ADD/SUB/MUL/DIV`, `MIN/MAX`, `ABS/NEG/COPYSIGN`, rounding ops) plus ordered wasm comparisons lowered from LLVM `setcc`; there are also canonicalization patterns mapping `frint`/`froundeven` to wasm `nearest`. It depends on conversion ops from `WebAssemblyInstrConv.td` for mixed-width `copysign` fixes and on the shared instruction-format layer. Risks/study notes: wasm comparison semantics are encoded through ordered/unordered condition choices, and `select` folds non-boolean i32 conditions by exploiting wasm’s “nonzero is true” behavior rather than LLVM’s stricter boolean-content model.
