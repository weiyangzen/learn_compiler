# Research: sources/perfetto/src/protovm/executor.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/executor.cc`
- Purpose: concrete execution primitives that parser delegates to for cursor movement, register IO, and data mutations.
- Key symbols: `EnterField`, `EnterRepeatedFieldAt`, `EnterRepeatedFieldByKey`, `ReadRegister`, `WriteRegister`, `Delete`, `Merge`, `Set`; registers are 32 optional `uint64_t` slots.
- Dependencies/integration: bridges `Parser` with `RoCursor` and `RwProto::Cursor`; dst navigation honors `create_if_not_exist`, src never does for mapped repeated fields.
- Risks/study notes: mapped repeated-field lookup is explicitly unsupported on src; register misuse is an abort, not a normal error; `Merge` insists src is bytes and `Set` accepts either scalar or bytes, matching VM op semantics.
