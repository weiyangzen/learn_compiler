# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1b.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1b.s`
Purpose: positive encoding coverage for `st1b` 2-vector and 4-vector forms. Symbols/config: enabled by `+sme2` or `+sve2p1`; tests register-offset, base-only, and `mul vl` addressing without scaling suffix for bytes. Deps/integration: encode/decode/unknown round-trip for structured stores. Risks/study: reference file for how list width toggles encoding bits in byte stores.
