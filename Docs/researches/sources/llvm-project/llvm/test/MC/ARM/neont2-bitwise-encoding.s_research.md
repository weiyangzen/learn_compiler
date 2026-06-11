# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-bitwise-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-bitwise-encoding.s`
Thumb-2 NEON logical-op test for `vand`, `veor`, `vorr`, `vbic`, `vorn`, `vmvn`, and the mask-based `vbsl`/`vbit`/`vbif`. The interesting dependencies are operand order and destination-as-mask behavior for the select/bit insert family, plus commented-out immediate forms intentionally not checked here. It anchors the basic NEON logical encoder and highlights a risk area where mnemonic families differ by only a few opcode bits.
