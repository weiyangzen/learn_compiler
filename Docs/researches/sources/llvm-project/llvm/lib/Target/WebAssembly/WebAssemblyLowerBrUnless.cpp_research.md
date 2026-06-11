# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerBrUnless.cpp

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerBrUnless.cpp`
Implements a cleanup pass lowering pseudo `BR_UNLESS` into real `BR_IF` with an inverted condition. The main logic first tries to invert an existing stackified compare in place by swapping opcodes (`EQ`↔`NE`, relational inverses, `EQZ_I32` elimination), and falls back to inserting `EQZ_I32` on the condition when direct inversion is unavailable. It depends on `WebAssemblyFunctionInfo` stackification state, `MachineRegisterInfo` def-use queries, and wasm compare opcode coverage from the generated instruction set. Risks/study notes: the pass preserves CFG shape but may add an extra instruction on fallback paths, and its fast-path inversion only covers known scalar compare opcodes, so unfamiliar condition producers automatically degrade to the `eqz` rewrite.
