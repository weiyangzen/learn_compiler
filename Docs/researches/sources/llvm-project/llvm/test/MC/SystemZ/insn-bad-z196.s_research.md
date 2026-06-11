# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z196.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z196.s`
- **Purpose:** Negative MC coverage for Linux SystemZ at `-mcpu=z196` and alias `-mcpu=arch9`, validating both unsupported facilities and a very wide set of operand/register-pair constraints.
- **Important configuration:** Two `RUN` lines ensure both CPU spellings behave identically. The test is entirely stderr-driven through `FileCheck`.
- **Key coverage:** The file spans floating-point conversion/rounding instructions (`cdf*`, `cxf*`, `fidbra`, etc.), execution-hint and transactional-execution instructions (`bpp`, `bprp`, `etnd`, `tabort`, `tbegin`, `tbeginc`, `tend`), message-security register-pair instructions (`kmctr`, `kmf`, `kmo`), numerous load/store/ALU forms with 20-bit displacement checks, and feature-gated instructions such as `dfp-zoned-conversion`, `enhanced-dat-2`, `processor-assist`, `miscellaneous-extensions`.
- **Dependencies:** SystemZ MC parser, branch offset validators, floating-point register-pair rules, facility-feature tables, and FileCheck.
- **Integration role:** This is a major regression net for pre-zEC12 architecture behavior. It ties together disparate backend subsystems: branch relocation bounds, addressing modes, register pairing, facility gating, and mnemonic availability.
- **Risks:** Extremely large surface area makes it brittle and harder to refactor. Many checks depend on exact diagnostic categories like `invalid register pair` versus `invalid operand`; backend changes in validation ordering can cascade.
- **Study notes:** Best read by category, not linearly: floating-point convert/round group, crypto pair rules, load/store-and-test addressing group, then transactional/execution-hint feature gates. The repeated boundary values expose common SystemZ immediate widths: 4-bit, 12-bit, 20-bit signed, 16-bit signed, and branch-offset classes.
