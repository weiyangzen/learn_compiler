# Research: sources/llvm-project/llvm/test/MC/ARM/cde-vec-pred.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cde-vec-pred.s`
- Purpose: tests VPT-block predication semantics for MVE-flavored CDE vector instructions.
- Important symbols/config: `thumbv8.1m.main`, `+mve.fp`, `+cdecp0/+cdecp1`; checks `vptete`/`vpte` plus `vcx1t`, `vcx1ae`, `vcx2t`, `vcx2ae`, `vcx3at`, `vcx3e`, then negative cases for missing expected `t` predication and wrong register class.
- Dependencies/integration: couples MVE predicate-state tracking with CDE vector instruction decoding.
- Risks/study notes: unlike normal IT tests, errors here are about VPT predicate letters (`t`/`e`/none); useful if predicate-state bugs appear only with MVE encodings.
