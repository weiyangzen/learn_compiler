# Research: sources/perfetto/src/trace_processor/plugins/base64_functions/base64.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/base64_functions/base64.cc`
Implements `__intrinsic_base64_decode`, accepting text or blob, rejecting numeric inputs, decoding with `base::Base64Decode`, and returning ownership-transferred raw bytes to SQLite. Important details are `base::Base64DecSize`, `malloc` + `FreeDeleter`, and `sqlite::result::RawBytes(..., free)`. Risks are function-name discoverability only through registration, invalid-input erroring rather than NULL, and manual allocation path correctness depending on decoder length contracts.
