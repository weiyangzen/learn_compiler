# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z16.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z16.s`
- **Purpose:** Negative MC test for `llvm-mc -triple s390x-linux-gnu -mcpu=z16`; it verifies assembler diagnostics for unsupported facility-gated instructions and malformed operands/addressing on z16-targeted SystemZ assembly.
- **Important configuration:** The `RUN` lines use `not llvm-mc ... 2> %t` and `FileCheck < %t %s`, so the file is asserting stderr diagnostics, not encoding output. `#CHECK:` lines pin exact error classes and the rejected source line.
- **Key coverage:** Large groups of instructions are expected to fail with feature requirements such as `miscellaneous-extensions-4`, `concurrent-functions`, `message-security-assist-extension12`, `vector-enhancements-3`, and `vector-packed-decimal-enhancement-3`. Separate clusters validate immediate ranges, displacement ranges, and “invalid use of indexed addressing”.
- **Dependencies:** Relies on the SystemZ MC parser, feature predicates for z16, operand/range validators, and FileCheck’s ordered matching.
- **Integration role:** This is regression coverage for backend feature gating and operand parsing across scalar, crypto, control, and vector/vector-decimal instruction families. It helps ensure new instruction additions do not silently become accepted for the wrong CPU level.
- **Risks:** The file is very broad and string-literal-driven; small wording changes in diagnostics or instruction formatting can break many checks. Because many mnemonics are grouped by facility, a backend bug can produce high blast radius.
- **Study notes:** Read it as a catalog of z16-visible “must reject” cases: first facility gating, then address-form checks, then immediate-field bounds. The vector section is especially useful for seeing which q-form and decimal/vector-enhancement instructions are intentionally unavailable.
