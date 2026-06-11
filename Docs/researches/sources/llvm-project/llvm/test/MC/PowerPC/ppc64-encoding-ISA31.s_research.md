# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ISA31.s

Source group: `group-006930-ac68abf75f6d`
Grouped report: `Docs/researches/groups/group-006930-ac68abf75f6d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ISA31.s`
- Purpose: large ISA 3.1 encoding conformance suite for prefixed instructions, MMA/matrix ops, new vector/scalar ops, hash/wait/sync forms, and extended mnemonics, again checked in BE and LE modes.
- Important symbols/configuration: heavily exercises prefixed load/store and immediate forms such as `plxv/plxvp/pstxv/paddi/pli/pld/plwa`; matrix/vector families like `pmxvf*`, `xvf*`, `xvi*`, `xxeval`, `xxpermx`, `xxblendv*`; newer control/data ops like `setbc`, `hashst/hashchk`, `wait`, `sync`, and alias forms like `pla`, `psubi`.
- Dependencies: depends on `llvm-mc --show-encoding`, PowerPC ISA 3.1 feature support, prefixed 8-byte instruction encoding logic, operand-range handling for large immediates, and FileCheck’s multi-line `CHECK-*-SAME` matching.
- Integration role: this is the main assembler regression net for ISA 3.1 opcode tables and mnemonic aliases, especially where encodings span 64-bit prefixed forms or have many closely related variants.
- Risks: the file is very broad but still mostly positive-path; visible check-prefix typos such as `CECHK-LE-SAME` can silently weaken coverage, and the density of near-duplicate cases makes maintenance error-prone.
- Study notes: useful subthemes are boundary testing of prefixed immediates (`8589934591`, `-8589934592`, `4294965249`), opcode-family deltas between base and suffixed forms (`pp/pn/np/nn`), and alias-to-canonical mappings (`pla -> paddi`, `pause_short -> wait 2 0`, `hwsync/wsync/ptesync -> sync variants`).
