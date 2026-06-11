# Research: sources/mold/test/arch-x86_64-apx-gotpcrelx.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-apx-gotpcrelx.sh`
x86-64 APX regression for `R_X86_64_CODE_4_GOTPCRELX`. When `foo` is local, the load should relax to `lea`; when it comes from a DSO, it should stay `mov`. Uses Intel SDE because APX hardware may be unavailable.
