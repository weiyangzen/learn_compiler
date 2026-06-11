# Research: sources/perfetto/src/protozero/filtering/filter_bytecode_common.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/filtering/filter_bytecode_common.h`
- Purpose: shared opcode definitions for proto filtering bytecode.
- Key symbols: `FilterOpcode` enum includes simple field, range, nested field, string-filter, and string-filter-with-semantic-type opcodes; `kOpcodeMask` / `kOpcodeShift` define packed word encoding.
- Dependencies/integration: consumed by bytecode generator/parser and filtering runtime.
- Risks/study notes: opcode encoding reserves low 3 bits for opcode, so field ids are packed by left-shifting; new opcodes must preserve that contract.
