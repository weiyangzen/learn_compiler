# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCInstPrinter.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCInstPrinter.cpp`
- Purpose: prints `MCInst`s back to PowerPC assembly, including aliases, custom branch formatting, special relocation syntax, register naming policy, and several hand-printed extended mnemonics.
- Important symbols: command-line toggles `ppc-asm-full-reg-names`, `ppc-vsr-nums-as-vr`, `ppc-reg-with-percent-prefix`; `printInst`; `printOperand`; `printPredicateOperand`; memory/branch/TLS printers; and generated `PPCGenAsmWriter.inc`.
- Dependencies: PowerPC predicates/specifiers, MC asm info, instruction/register info, target triple, and alias writer tables.
- Integration: this is the textual-output half of the MC layer and must mirror parser expectations, especially for `dcbt`, `dcbf`, `slwi/srwi`, TLS calls, and the `R_PPC64_PCREL_OPT` sequence.
- Risks: several custom paths rely on strong type assumptions about expression operands. `printNegS32ImmOperand` does not negate immediate values despite its name, which is worth checking at call sites. AIX-specific and linker-optimization-specific printing adds format-dependent complexity.
- Study notes: `S_PCREL_OPT` deliberately prints as `"<<invalid>>"` in generic specifier tables, then this printer/streamer pair reconstruct the intended `.reloc` syntax manually.
