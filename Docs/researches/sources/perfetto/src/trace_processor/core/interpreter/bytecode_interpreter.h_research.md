# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter.h`
- Purpose: public template interface for the bytecode VM, parameterized by a `ValueFetcher` implementation.
- Important symbols: `Interpreter<FilterValueFetcherImpl>`, `Initialize`, `Execute`, `GetRegisterValue`, and `SetRegisterValue`.
- Dependencies: requires `ValueFetcher`, `BytecodeVector`, register state types, and `StringPool`.
- Integration role: provides the minimal runtime shell around `InterpreterState`; actual opcode behavior is defined in `bytecode_interpreter_impl.h`.
- Risks: move is disabled because state is large; callers must include the impl header or otherwise instantiate `Execute`. Register accessors are type-sensitive but unchecked beyond variant type assumptions.
- Study notes: this header is intentionally thin; almost all interesting behavior lives in the templated impl and outlined `.cc` helpers.
