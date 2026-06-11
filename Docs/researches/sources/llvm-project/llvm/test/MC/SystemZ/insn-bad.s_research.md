# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad.s

Source group: `group-006946-43db144f8ad6`
Grouped report: `Docs/researches/groups/group-006946-43db144f8ad6_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad.s`
Negative assembler test for LLVM’s SystemZ `llvm-mc` frontend. It deliberately feeds malformed mnemonics, out-of-range immediates/displacements, bad register pairs, illegal indexed forms, and unsupported feature-gated instructions, then checks that assembly fails and emits the expected diagnostics.

Important configuration is entirely in the `RUN:` lines: the file is executed under `llvm-mc -triple s390x-linux-gnu` for both `-mcpu=z10` and `-mcpu=arch8`, with `not` asserting failure and `FileCheck` matching stderr. The repeated `#CHECK:` pairs bind a specific bad source line to a specific error class, mainly `invalid operand`, `invalid register pair`, `invalid use of indexed addressing`, `missing length in address`, `offset out of range`, `invalid instruction`, and `instruction requires: ...`. Visible feature gates include `fp-extension`, `high-word`, `distinct-ops`, `interlocked-access1`, `message-security-assist-extension3/4`, `population-count`, and `reset-reference-bits-multiple`.

Dependencies are LLVM’s lit test runner, `llvm-mc`, `FileCheck`, and the SystemZ MC parser/matcher/feature tables that define operand ranges and instruction availability. Integration-wise, this is regression coverage for the assembler diagnostics layer, not encoding or execution behavior: it protects operand parsing, address-form validation, mnemonic alias handling, and CPU/feature gating across a very broad slice of the ISA. The file also acts as a catalog of SystemZ operand contracts, especially displacement widths, immediate bounds, register-pair alignment rules, decimal/string instruction length syntax like `d(l,b)`, and PC-relative branch offset constraints.

Risks: the test is extremely large and repetitive, so edits are easy to miss and failures can be noisy; it is also brittle to diagnostic wording and source echo formatting because `FileCheck` matches exact text. Coverage is broad but shallow per case: it confirms rejection paths, not that nearby valid forms assemble correctly. Study notes: scan it by error family rather than opcode; the recurring boundaries (`4096`, `524288`, `32768`, `1 << 32`, branch offsets around `0x10000` / `0x100000000`) expose the architectural field widths the assembler enforces.
