# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.h`
Declares the register-info API and exposes helper accessors for stack/base/global-base registers and integer reg classes. The notable contract is cross-class copy support (`getCrossCopyRegClass` maps CCR to `DR16`), plus helpers used heavily by `InstrInfo` (`getMatchingMegaReg`, `getMaximalPhysRegClass`, spill order). Study note: this interface is broader than pure allocation metadata; it also encodes several target-specific legality assumptions consumed during pseudo expansion.
