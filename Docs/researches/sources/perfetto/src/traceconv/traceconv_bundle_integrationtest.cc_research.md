# Research: sources/perfetto/src/traceconv/traceconv_bundle_integrationtest.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/traceconv_bundle_integrationtest.cc`
- Purpose: end-to-end CLI tests for `traceconv bundle`.
- Coverage: verifies TAR members, byte-for-byte copied `trace.perfetto`, parseable `deobfuscation.pb`, repeated `--proguard-map`, empty-package maps, missing-file failures, missing-arg failures, and `--no-auto-proguard-maps` with explicit maps.
- Study notes: `ReadTarMembers` documents the expected USTAR layout assumptions; tests also pin expected member names and deobfuscation packet contents.
