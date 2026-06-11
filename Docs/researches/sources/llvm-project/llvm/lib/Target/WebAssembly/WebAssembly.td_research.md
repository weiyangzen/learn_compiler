# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssembly.td

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssembly.td`
- Purpose: root TableGen description of the Wasm target.
- Important configuration: defines subtarget features (`atomics`, `multivalue`, `reference-types`, `tail-call`, etc.), processor models (`mvp`, `generic`, `lime1`, `bleeding-edge`), register-bank/includes, pointer register remapping for wasm64, and asm parser/writer/target records.
- Integration/risk/study notes: generated MC, register, instruction, and GlobalISel artifacts in this subset ultimately derive from this file and its includes; processor feature bundles encode backend policy, not just ISA facts.
