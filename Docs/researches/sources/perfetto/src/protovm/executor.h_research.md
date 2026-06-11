# Research: sources/perfetto/src/protovm/executor.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/executor.h`
- Purpose: declares VM runtime cursor bundle plus a virtual executor seam for unit testing parser flow independently from data structures.
- Key symbols: `Cursors` contains src, dst, selected cursor enum, `create_if_not_exist`, and `innermost_saved_dst` alias-tracking pointer; `Executor` methods are virtual.
- Dependencies/integration: depends on `error_handling`, `ro_cursor`, `rw_proto`, and generated cursor enum from `vm_program.pbzero`.
- Risks/study notes: `innermost_saved_dst` is parser-facing state used to prevent deletion of aliased dst cursors; only 32 registers exist because `registers_` is fixed-size.
