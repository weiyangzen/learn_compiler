# Research: sources/llvm-project/llvm/test/MC/PowerPC/invalid-instructions-spellcheck.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/invalid-instructions-spellcheck.s`
Tests mnemonic spell-check suggestions for invalid instructions. It covers no suggestion for very distant strings, single suggestion (`vmaxfpg` -> `vmaxfp`), multi-suggestion lists, and missing-instruction syntax; this is parser UX logic rather than target semantics.
