# Research: sources/llvm-project/llvm/test/MC/ARM/neon-crypto.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-crypto.s`
Purpose: validates ARMv8 crypto/NEON instructions for AES, SHA1/SHA256, and polynomial multiply (`vmull.p64`). Dependencies/integration: the file checks both encodings under `armv8 +crypto` and rejection under plain `armv7`, making it a clean feature-gate regression for crypto extensions layered on NEON.
