# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrControl.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrControl.td`
Covers structured control-flow instructions: `BR_IF`, pseudo `BR_UNLESS`, `BR`, `BR_TABLE_{I32,I64}`, block markers (`BLOCK`, `LOOP`, `IF`, `ELSE`, `END_*`), returns, traps, and the full exception-handling instruction set. Important configuration is via instruction flags (`isBranch`, `isTerminator`, `isBarrier`, `isNotDuplicable`) and feature predicates, especially `HasExceptionHandling`; it also defines custom asm operand classes `brlist` and `catch_list`. Integration role is central: branch/return patterns map SelectionDAG nodes to wasm structured CFG, while EH pseudos (`CATCH*`, `CLEANUPRET`, `CATCHRET`) feed later legalization/preparation passes. Risks/study notes: new and legacy EH forms coexist, `BR_UNLESS` is codegen-only, and `END_*` all share opcode `0x0b`, so downstream canonicalization/disassembly must disambiguate by context.
