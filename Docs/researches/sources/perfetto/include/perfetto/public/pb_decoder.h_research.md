# Research: sources/perfetto/include/perfetto/public/pb_decoder.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/pb_decoder.h`
- Purpose: inline iterator-style wrapper around protobuf decoder ABI plus typed field extractors.
- Key symbols: `PerfettoPbDecoderIterator`, `IterateBegin`, `IterateNestedBegin`, `IterateNext`, getters for `Uint32/Int32/Uint64/Int64/Bool/Float/Double`.
- Dependencies/integration: depends on `pb_decoder_abi.h`, wire-type constants from `pb_utils.h`, and cast macros.
- Risks/study notes: getters intentionally allow coercions across wire types (`fixed64` to `uint32`, `fixed32` to `double`, etc.); caller must decide whether that permissiveness matches schema expectations.
