# Research: sources/perfetto/src/protovm/error_handling.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/error_handling.h`
- Purpose: defines ProtoVM-local status model and macros for structured error/abort propagation with stacktraces.
- Key symbols: `Status` (`kOk`, `kError`, `kAbort`), `StatusOr<T>` with inline storage or `unique_ptr<Stacktrace>`, and macros `PROTOVM_ABORT`, `PROTOVM_RETURN`, `PROTOVM_RETURN_IF_NOT_OK`, `PROTOVM_ASSIGN_OR_RETURN`.
- Dependencies/integration: layered on Perfetto logging/compiler annotations, but intentionally separate from generic `base::StatusOr`; used throughout parser/executor/cursor code to distinguish recoverable errors from VM-program aborts.
- Risks/study notes: move-only, no copy semantics; abort stacktrace is only allocated for `kAbort`; implicit constructors are deliberate for ergonomic returns but widen conversion surface, especially `StatusOr<U> -> StatusOr<void>`.
