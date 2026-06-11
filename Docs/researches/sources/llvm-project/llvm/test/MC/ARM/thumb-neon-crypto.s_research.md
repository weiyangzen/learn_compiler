# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-neon-crypto.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-neon-crypto.s`
Purpose: checks Thumbv8 + `+neon,+crypto` encodings for AES, SHA1/SHA256, and polynomial multiply instructions. Important symbols are the instruction mnemonics themselves (`aesd`, `sha1c`, `vmull.p64`) and the required feature gate in the RUN line. Integration role is encoder coverage for ARM crypto NEON forms; risk is feature-coupling, since disabling either `+neon` or `+crypto` would invalidate most of the file.
