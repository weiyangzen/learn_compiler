# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/independent-load-stores.s

Source group: `group-007147-4bcda01237f9`
Grouped report: `Docs/researches/groups/group-007147-4bcda01237f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/independent-load-stores.s`
- Purpose: tests alias-analysis impact in `llvm-mca` on Skylake server by running ten independent memory RMWs and comparing `-noalias` default behavior against `-noalias=false`.
- Important configuration: two `RUN` lines share the same body and use FileCheck prefixes `ALL`, `NOALIAS`, and `YESALIAS`. CPU is `skylake-avx512`; mode is `-timeline -timeline-max-iterations=1`. The only instructions are `addq $44, offset(%r14)` with distinct offsets.
- Dependencies/integration: depends on load/store queue and alias-model behavior inside `llvm-mca`, plus SKX resource modeling. This is not just a port test; it is a pipeline-scheduling/false-dependence test.
- Risks: offset-based independence is assumed from the visible addresses; any change in alias heuristics or conservative memory handling drastically changes total cycles and queue wait times, as the paired expectations show (`1009` vs `7003` cycles). Timeline formatting is also part of the contract.
- Study notes: this is a clean demonstration of why alias modeling matters. With no aliasing, stores overlap and only queue pressure grows gradually; with aliasing enabled, later instructions stall behind prior memory ops, and scheduler wait time explodes while per-instruction port pressure stays the same.
