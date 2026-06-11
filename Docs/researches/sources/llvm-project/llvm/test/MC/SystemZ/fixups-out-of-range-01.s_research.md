# Research: sources/llvm-project/llvm/test/MC/SystemZ/fixups-out-of-range-01.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-out-of-range-01.s`
- Purpose: verifies range checking for symbolic displacement fixups in classic 12-bit and 20-bit address forms.
- Important symbols/configuration: `la %r1, b-a(%r1)` must exceed unsigned-12 range; `lay %r1, d-c(%r1)` must exceed signed-20 range; later `lay %r1, b-a(%r1)` is explicitly in range; `.comm` sizes set exact symbol distances.
- Dependencies: assembler expression folding, range validation for displacement fixup kinds, and deterministic common-symbol sizing.
- Integration role: regression test for out-of-range diagnostics produced from symbol differences, not just numeric immediates.
- Risks: depends on exact object layout implied by `.comm` sizes; if section-placement semantics changed, expected distances would shift.
- Study notes: this is a compact example of using symbol allocation sizes to synthesize specific displacement magnitudes.
