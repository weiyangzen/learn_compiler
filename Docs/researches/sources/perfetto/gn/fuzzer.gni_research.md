# Research: sources/perfetto/gn/fuzzer.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/fuzzer.gni`
Small compatibility shim: in standalone builds it imports the real standalone fuzzer template, while in Chromium/embedder builds it defines a no-op `perfetto_fuzzer_test` group to suppress GN warnings. Its integration role is build-graph normalization across environments. Risk is low; the main study point is that fuzzers are deliberately unsupported in non-standalone configurations here.
