# Research: sources/mold/test/arch-x86_64-apx-gottpoff.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-apx-gottpoff.sh`
APX TLS regression for `R_X86_64_CODE_4_GOTTPOFF`. Executables with and without relaxation must correctly read a TLS variable through `%r16`, covering APX register-extended TLS relocation handling.
