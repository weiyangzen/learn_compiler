# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-dfp.s

Source group: `group-006930-ac68abf75f6d`
Grouped report: `Docs/researches/groups/group-006930-ac68abf75f6d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-dfp.s`
- Purpose: decimal floating-point encoding suite covering arithmetic, comparisons, quantization/rounding, conversions, encoding/decoding helpers, shifts, and test/classify instructions.
- Important symbols/configuration: key families include arithmetic (`dadd/dsub/dmul/ddiv` and `*q` forms), comparisons (`dcmpu/dcmpo`), quantize/round (`dquai/dqua/drrnd/drint*`), conversions (`dctdp/dctqpq/drsp/drdpq/dcffix/dctfix/dcffixqq/dctfixqq`), digit/exponent helpers (`ddedpd/denbcd/dxex/diex`), decimal shifts (`dscli/dscri`), and tests (`dtstdc/dtstdg/dtstex/dtstsf/dtstsfi`).
- Dependencies: depends on DFP opcode support in `llvm-mc`, correct dotted-form record-bit encoding, and BE/LE byte-order verification through FileCheck.
- Integration role: acts as assembler regression coverage for the DFP ISA subset, which matters for compilers/toolchains targeting hardware decimal arithmetic and for preserving exact opcode mappings.
- Risks: broad opcode coverage, but still mostly a spot-check matrix; it does not validate semantic constraints beyond encodability, nor interactions with rounding modes/status flags at execution time.
- Study notes: the repeated base vs `q` vs dotted-form structure makes it easy to compare opcode-field changes across closely related instructions.
