# Research: sources/perfetto/src/trace_processor/plugins/args/args.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/args/args.cc`
Registers `extract_arg` and `__intrinsic_arg_set_to_json`, then implements recursive JSON emission for `ArgNode`/`Variadic`. Important symbols are `WriteVariadic`, `WriteArgNode` overload set, `ExtractArgFunction::Step` type-checking and row lookup through `ArgExtractor`, and `ArgSetToJson::Step` reusing a filtered cursor, `ArgSet`, and `JsonSerializer` for lower allocation churn. Risks are lossy JSON handling for `Variadic::Type::kJson` (currently emitted as string), reliance on storage-backed string lifetime, and duplicate-key/arg-shape behavior delegated to `ArgSet::AppendArg`.
