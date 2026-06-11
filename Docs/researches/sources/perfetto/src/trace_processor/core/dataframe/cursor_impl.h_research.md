# Research: sources/perfetto/src/trace_processor/core/dataframe/cursor_impl.h

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/cursor_impl.h`
- Purpose: out-of-line implementation of `Cursor::Execute`.
- Important symbols: `Execute(FilterValueFetcherImpl&)` runs the interpreter, reads the `Span<uint32_t>` from `params_.output_register`, and sets `pos_`/`end_`.
- Dependencies: `bytecode_interpreter_impl.h` provides the interpreter execution machinery; `Span<uint32_t>` is the result-register type.
- Integration role: this is the bridge from compiled bytecode execution to cursor iteration state.
- Risks: assumes the plan’s output register really holds a `Span<uint32_t>`; cursor correctness depends on `output_per_row` and output layout having been planned consistently.
- Study notes: all iteration semantics in `cursor.h` depend on this span, so output materialization strategy in query planning directly shapes cursor behavior.
