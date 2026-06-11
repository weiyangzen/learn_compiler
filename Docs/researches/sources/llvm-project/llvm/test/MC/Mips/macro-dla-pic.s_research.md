# Research: sources/llvm-project/llvm/test/MC/Mips/macro-dla-pic.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla-pic.s`
- Purpose/config/deps/integration: PIC `dla` lowering test for N64 with and without `+xgot`. It exercises `%got_disp` vs `%got_hi/%got_lo`, `$gp`-relative sequences, `$25` call-specific relocations (`%call16`, `%call_hi`, `%call_lo`), `+8` offset adjustments, base-register addition, and local-label handling.
- Risks/study notes: Relocation-kind choices are ABI-critical and intentionally specific; the inline FIXME notes that GAS handles local-label XGOT cases differently. This is the key file for understanding PIC address materialization and the special status of register `$25`.
