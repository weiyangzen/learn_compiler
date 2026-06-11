# Research: sources/llvm-project/llvm/test/MC/X86/apx/crc32-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/crc32-intel.s`
- Purpose: Intel-syntax version of the `crc32` APX coverage, checking canonical Intel printing with explicit memory sizes.
- Important details: The same opcode bytes are validated while operand order flips to destination-first (`crc32 r23, r19`, `crc32 ecx, word ptr [...]`). This ensures consistent Intel front-end behavior; study note is that the file clarifies how source width is inferred from the memory type rather than the mnemonic suffix.
