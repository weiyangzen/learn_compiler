# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CSETest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CSETest.cpp`
- Purpose: exercises GlobalISel common-subexpression elimination and builder-driven constant folding via `GISelCSEInfo` and `CSEMIRBuilder`.
- Key symbols: `TestCSE` covers opcode-level deduplication, COPY-on-hit behavior, constant/vector/fp constant reuse, `G_UNMERGE_VALUES`, FP op flags affecting hash keys, observer-backed discovery of non-CSE-built instructions, and immediates in ops like `G_EXTRACT` / `G_SEXT_INREG`; later tests cover config gating (`CSEConfigConstantOnly`), insert-point repair on immediate-next hits, and constant folding for `CTLZ`, `CTTZ`, `ICMP`.
- Dependencies/integration/risks/study notes: built on `AArch64GISelMITest`, `MachineIRBuilder`, and `CheckMachineFunction`; pointer-identity assertions mean these tests are sensitive to builder/CSE internals, especially hashing of flags and vector constant materialization.
