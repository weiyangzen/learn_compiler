# Research: sources/perfetto/src/trace_processor/util/simple_json_parser.h

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/simple_json_parser.h`
- Purpose: higher-level wrapper around the lower-level JSON iterator that provides callback-based object/array traversal, typed accessors, skip support, and raw-scope capture.
- Important symbols: `FieldResult` communicates handled/skip/error outcomes from object-field callbacks; `Parse` initializes iterator state; `ForEachField` auto-skips nested unknown object fields when callback returns `Skip`; `ForEachArrayElement` leaves nested-scope consumption to the caller; `CollectRawObjectOrArray` returns raw bytes for the current nested value.
- Dependencies: `json_parser.h` iterator/value model, `base::Status`/`StatusOr`, status macros, and standard optional/variant/string-view types.
- Integration role: intended ergonomic facade for trace-processor code that parses small JSON fragments without directly manipulating the iterator parse stack.
- Risks: numeric getters accept both integer and double values via casts, so range/precision truncation is possible (`GetUint32` only checks non-negativity, not upper bound); arrays do not auto-skip unconsumed nested objects/arrays, so misuse can desynchronize traversal; parser copies the input JSON string internally, which is safe but adds allocation.
- Study notes: `SkipCurrentScope` is optimized for objects by using `ParseObjectFieldWithoutRecursing`, but arrays are skipped by recursive stepping; that difference matters if studying parse-stack behavior.
