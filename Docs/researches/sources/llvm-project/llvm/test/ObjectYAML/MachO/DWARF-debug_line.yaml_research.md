# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF-debug_line.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF-debug_line.yaml`
Purpose: round-trip a DWARF line table inside Mach-O. Important configuration is the prologue (`Version`, `PrologueLength`, `OpcodeBase`, standard opcode lengths), file table, and opcode stream including `DW_LNE_set_address` and `DW_LNE_end_sequence`; the check shows `obj2yaml` normalizes some opcode `Data` fields to `0` when they are not explicit payloads. Risk/study note: this is a good study fixture for line-program structure and for how dumping separates opcode identity from derived state-machine effects.
