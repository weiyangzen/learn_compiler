# Research: sources/mold/test/absolute-symbols.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/absolute-symbols.sh`
Validates runtime behavior when writing through an absolute symbol address. The test defines `foo = 0xa00008`, triggers SIGSEGV on store, and checks the reported fault address. Integration role is absolute-symbol relocation correctness in non-PIE executables; risk is broken absolute relocation encoding or address canonicalization.
