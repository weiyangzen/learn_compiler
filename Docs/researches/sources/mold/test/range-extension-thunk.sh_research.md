# Research: sources/mold/test/range-extension-thunk.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/range-extension-thunk.sh`
Purpose: checks linker-generated range-extension thunks for far calls between low/high-address sections. Important symbols/config: `.low` functions `fn1/fn2`, `.high` functions `fn3/fn4`, custom section starts `0x10000000`/`0x20000000`; both `-O0` and `-O2` binaries must run. Dependencies/integration: architecture-specific branch-range relaxation/thunk generation. Risks/study notes: many target skips document where this mechanism differs or QEMU is unreliable.
