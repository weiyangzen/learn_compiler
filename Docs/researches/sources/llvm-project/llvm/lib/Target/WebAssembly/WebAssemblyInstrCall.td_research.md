# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrCall.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrCall.td`
Defines TableGen call-family instructions for the WebAssembly backend, including `ADJCALLSTACK{DOWN,UP}` call-sequence markers and the split call pseudos `CALL_PARAMS`/`CALL_RESULTS`/`RET_CALL_RESULTS`. The key design point is variadic modeling: real calls are temporarily split so SelectionDAG/MI can represent variable operands/results, then recombined by a custom inserter; direct/indirect/tail/reference calls are gated by `HasTailCall` and `HasGC` as needed. It depends on the generic `I`/`NRI` instruction format layer and operand types like `function32_op`, `table32_op`, `TypeIndex`, `FUNCREF`. Main risk/study note: comments explicitly call out current 32-bit callee/table assumptions (`addr64` TODO) and custom printer/inserter behavior means call handling is spread across this file plus printer/lowering code.
