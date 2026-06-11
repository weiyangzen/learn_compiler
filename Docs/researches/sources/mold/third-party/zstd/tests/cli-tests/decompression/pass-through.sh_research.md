# Research: sources/mold/third-party/zstd/tests/cli-tests/decompression/pass-through.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/decompression/pass-through.sh`
Purpose: comprehensive pass-through behavior test for plain files in decompression-style modes and cat-style symlinks. Key cases: short files, symlinked `zstdcat`/`zcat`/`gzcat`, mixed compressed/plain inputs, legacy `-dcf`, explicit disablement failures. Dependencies: `platform.sh`, `ZSTD_SYMLINK_DIR`, shell utilities. Integration: directly covers CLI pass-through defaults and explicit toggles in `zstdcli.c`. Risks/study notes: one of the more behaviorally rich decompression tests; many semantics hinge on symlink-mode presets.
