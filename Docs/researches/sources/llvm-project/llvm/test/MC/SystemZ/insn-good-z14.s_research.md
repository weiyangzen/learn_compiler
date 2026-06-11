# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z14.s

Source group: `group-006947-617b5fb75a6b`
Grouped report: `Docs/researches/groups/group-006947-617b5fb75a6b_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z14.s`
- Purpose: positive MC-layer encoding regression test for SystemZ instructions gated to z14 and later. The `RUN` lines assemble with `llvm-mc` for `-mcpu=z14` and `-mcpu=arch12`, then pin exact emitted bytes with `FileCheck`.
- Important configuration: fixed target triple `s390x-linux-gnu`; heavy use of exact edge operands for signed 20-bit displacements (`-524288` to `524287`), 12-bit displacements, register aliases (`%r0` vs `0`, `%v0`, `%f0`), and condition/immediate fields.
- Important symbols/instruction groups: scalar integer/memory forms like `agh`, `lgg`, `mg`, `mgh`, `msc`, `msgc`, `sgh`; branch/immediate family `bi`, `bic` plus condition aliases such as `bio`, `bih`, `binle`, `biz`; crypto/control ops `irbm`, `kma`, `prno`, `tpei`; vector decimal/floating-point families such as `vap`, `vdp`, `vmp`, `vmsp`, `vrp`, `vsp`, `vsdp`, `vpsop`; large `vf*`/`wf*` blocks validate vector encodings and scalar/floating aliases that share opcodes.
- Dependencies: LLVM SystemZ assembler parser, operand matcher, alias tables, register-class handling, and encoding tables. The file depends on `llvm-mc` printing canonical mnemonics/operands that match the `CHECK` text.
- Integration role: this is a backend conformance net for ABI/binary-tooling-relevant behavior. It verifies not just opcode bytes, but also operand ordering, alias collapse, optional syntax variants, and immediate packing for many z14-added instructions.
- Risks: the file is very brittle by design. Any canonical-printing change, alias policy change, or operand pretty-print adjustment will break checks even if binary encoding stays valid. Coverage is almost entirely positive-path; there are no invalid-operand or feature-rejection cases here. The size also makes it easy to miss accidental duplication or stale cases.
- Study notes: treat it as a catalog of z14 encoding patterns. The repeated `%`/bare-register forms show accepted assembly syntax. The paired `v*` and `w*` sections are especially useful for understanding when SystemZ scalar FP mnemonics are really vector encodings with alternate register spelling.
