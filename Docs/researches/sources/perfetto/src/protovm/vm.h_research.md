# Research: sources/perfetto/src/protovm/vm.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/vm.h`
- Purpose: declares the VM abstraction and documents architecture.
- Key symbols: nested `ReadWriteState` wires program bytes into parser and initializes mutable state from optional initial bytes; `state_` is `variant<ReadWriteState, ReadOnlyState>`.
- Dependencies/integration: interface boundary consumers use to run compiled programs over incoming patches.
- Risks/study notes: cloning is intentionally private via copy ctor to force `CloneReadOnly()` semantics; initial incremental state is loaded with `SetBytes`, so malformed initial wire data would surface through `RwProto` laziness later.
