# Research: sources/perfetto/src/protovm/parser.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/parser.cc`
- Purpose: interprets a serialized `VmProgram` and drives execution against src/dst cursors.
- Key symbols: `Run`, `ParseInstructions`, `ParseInstruction`, `ParseMerge`, `ParseRegLoad`, `ParseSelect`, `ParseSelectRec`; abort-level handling distinguishes skip-current, break-outer, and abort-whole-program behaviors.
- Dependencies/integration: consumes `vm_program.pbzero` decoders and delegates effects to `Executor`; restores saved cursor frames around `select`.
- Risks/study notes: delete safety is subtle: parser aborts if a `del` would invalidate a dst cursor snapshot held by an enclosing `select`; repeated-field selection supports three path forms: iterate (`is_repeated`), indexed (`array_index` next component), and mapped (`map_key_field_id` + register); empty-path `select` still creates aliasing hazards.
