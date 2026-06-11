# Research: sources/perfetto/gn/standalone/fuzzer.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/standalone/fuzzer.gni`
Standalone implementation of `perfetto_fuzzer_test`: when `is_fuzzer` is true it builds an executable and links either `//gn:libfuzzer` or a supplied `link_fuzzer`, otherwise it emits an empty group. Integration role is conditional fuzz target materialization for OSS-Fuzz/standalone builds. Risk is low; the key detail is that non-fuzzer builds keep the target graph shape without producing binaries.
