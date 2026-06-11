# Research: sources/llvm-project/llvm/lib/Target/X86/X86FixupBWInsts.cpp

Source group: `group-006615-7c974b242812`
Grouped report: `Docs/researches/groups/group-006615-7c974b242812_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FixupBWInsts.cpp`
- Purpose: late post-RA cleanup pass that widens selected byte/word ops to 32-bit equivalents when safe, mainly to avoid partial-register false dependencies and sometimes to save code size (especially for 16-bit encodings with operand-size override).
- Architecture: `X86FixupBWInstImpl` runs per block with `LiveRegUnits`, collecting replacements while scanning backward, then applies them after analysis so newly inserted wide ops do not perturb liveness decisions. The pass requires `NoVRegs`.
- Key safety predicate: `getSuperRegDestIfDead()` checks whether the 32-bit super-register of the original destination is dead except for the low subregister, using regunit liveness plus extra reasoning for MOV-like ops because x86 subregister liveness is not fully tracked. High-8 destinations are rejected.
- Transform set: `tryReplaceInstr()` handles `MOV8rm -> MOVZX32rm8`, `MOV16rm -> MOVZX32rm16`, `MOV8rr/MOV16rr -> MOV32rr`, and 16-bit sign/zero-extensions from 8-bit sources to 32-bit forms. Replacement helpers preserve memoperands and propagate debug-instr substitutions.
- Tuning policy: optimization can be globally disabled with hidden `-fixup-byte-word-insts`; size sensitivity comes from `shouldOptimizeForSize(&MBB, PSI, MBFI)`. Example: 8-bit loads are only widened when not optimizing for size because the zero-extending load costs an extra byte, while 16-bit loads/copies are always attractive.
- Risks/assumptions: correctness depends on post-RA physical-register liveness being conservative enough; copy widening assumes identical subregister indices between source and destination; the pass intentionally avoids CBW-formation interference (`MOVSX16rr8` on `AX/AL`). Because it uses explicit opcode lists, new candidate instructions require manual auditing.
- Study notes: this is a good example of a backend micro-optimization pass that is neither generic legalization nor peephole algebra; it is specifically about x86 register semantics, encoding size, and microarchitectural partial-register behavior.
