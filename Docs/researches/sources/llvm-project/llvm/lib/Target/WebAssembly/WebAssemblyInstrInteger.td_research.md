# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInteger.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInteger.td`
Defines scalar integer arithmetic, comparisons, `eqz`, selects, and wide-arithmetic extensions. Important symbols are the reusable `UnaryInt`/`BinaryInt`/`ComparisonInt` multiclasses, trap-capable divide/remainder ops marked `hasSideEffects`, shift/rotate mask-folding patterns, and `HasWideArithmetic`-gated 128-bit-like helpers (`I64_ADD128`, `I64_SUB128`, `I64_MUL_WIDE_{S,U}`) backed by custom wasm SDNodes. It integrates directly with SelectionDAG integer nodes and with conversion ops such as `I64_EXTEND_U_I32`. Risks/study notes: shift count masking is intentionally optimized away because wasm masks counts implicitly, and wide arithmetic is a non-MVP extension path with custom nodes rather than normal LLVM scalar arithmetic.
