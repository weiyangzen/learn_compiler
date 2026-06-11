# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVsimd-invalid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVsimd-invalid.s`
Purpose: exhaustive negative test coverage for CORE-V SIMD-style instruction parsing and immediate validation.

Important symbols/configuration: assembled with `+xcvsimd`; covers a very large surface including arithmetic, averages, min/max, shifts, logical ops, absolute value, dot products, extraction/insertion/shuffle/pack, comparisons, complex multiply/conjugate/subrotate, and scaled divide variants. Common checks are:
- invalid register operands (`0` in register slots)
- too few/too many operands
- immediate range enforcement, varying by mnemonic family:
  - signed small immediates `[-32, 31]`
  - unsigned lane/control immediates `[0, 63]`
  - shift bounds `[0, 15]` for halfword lanes and `[0, 7]` for byte lanes

Dependencies/integration: assembler diagnostics only; there is no visible valid counterpart in this prompt subset, so this file mainly documents operand contracts and diagnostic expectations.

Risks: extremely high maintenance burden because of repetition and breadth. Any mnemonic rename, operand-shape change, or diagnostic wording update will cause large churn. Since only invalid cases are visible here, positive encoding/disassembly coverage must exist elsewhere to balance confidence.

Study notes: despite its size, this file is useful as a taxonomy of the XCVsimd ISA surface and its immediate classes. The suffixes encode semantics consistently:
- `.h` vs `.b` for halfword/byte lane width
- `.sc` / `.sci` for scalar and scalar-immediate variants
- `.div2/.div4/.div8` for scaled complex/arithmetic forms
