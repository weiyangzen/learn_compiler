# Research: sources/llvm-project/llvm/test/MC/Mips/macro-dla-bad.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla-bad.s`
- Purpose/config/deps/integration: Negative PIC-mode test for `dla` on `mips64`/`mips3` with ABI `n64`. Under `.option pic2`, symbol offsets beyond the supported signed 16-bit range must fail, including forms with base registers and special register `$25`.
- Risks/study notes: This documents an explicit current limitation: “large offset … not currently supported.” If support is later added, this file is one of the places that must change first.
