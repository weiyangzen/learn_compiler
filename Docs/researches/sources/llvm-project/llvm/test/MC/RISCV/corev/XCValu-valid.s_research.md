# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCValu-valid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCValu-valid.s`
Purpose: positive encoding/disassembly coverage for the CORE-V ALU extension.

Important symbols/configuration: uses `riscv32`, `--mattr=+xcvalu`, `-M no-aliases`, object round-trip with `llvm-objdump`, plus a no-extension rejection path. It covers a broad matrix of unary, ternary, and ternary-plus-immediate instructions with representative register choices and immediates `0`, `16`, `31`.

Dependencies/integration: validates assembler encoding bytes, objdump canonical mnemonics, and extension gating for XCValu.

Risks: alias/canonicalization behavior is part of the contract here. `cv.slet`/`cv.sletu` assemble, but the checked disassembly output is `cv.sle`/`cv.sleu`; that means mnemonic normalization is intentional and must stay stable if tests are to remain meaningful.

Study notes: this file is the clearest visible inventory of XCValu instruction families and opcode differentiation. The immediate-bearing instructions show a consistent 5-bit immediate field pattern, while register-only variants differ mainly in the high opcode byte.
