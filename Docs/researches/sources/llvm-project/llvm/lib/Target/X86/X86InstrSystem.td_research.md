# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrSystem.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSystem.td`
- Purpose: defines privileged/system-facing X86 instructions, prefixes, control/debug/segment register moves, descriptor-table ops, MSR/XSAVE/CET/FSGSBase/INVPCID/PTWRITE/etc. for assembler, disassembler, and some intrinsic lowering.
- Important symbols/config: large clusters include timestamp/syscall/trap ops (`RDTSC`, `RDTSCP`, `TRAP`, `INT*`, `SYSCALL`), I/O (`IN*`, `OUT*`), control/debug register moves, segmentation ops, descriptor-table ops (`SGDT`, `LIDT`, `LLDT`, etc.), MSR ops (`RDMSR`, `WRMSR`, `URDMSR/UWRMSR`), CET ops, XSAVE family, FSGSBase, `INVPCID`, `RDPID`, `PTWRITE`, `PCONFIG`.
- Dependencies: uses the generic instruction templates from `X86InstrUtils.td` (`I`, `Ii8`, `RI`, `PseudoI`), predicates (`In64BitMode`, feature flags like `HasXSAVE`, `HasINVPCID`, `HasPTWRITE`), and numerous target intrinsics (`int_x86_*`) for semantic patterns.
- Integration role: this is a core declarative database for non-ordinary instructions. It exposes feature gating, implicit register clobbers/uses, scheduling class `WriteSystem`, and SelectionDAG patterns for intrinsics and special DAG nodes like `debugtrap`.
- Risks: semantic coverage is uneven by design. Many instructions have empty patterns and exist only for asm/disasm/MC, while others lower intrinsics directly. Missing or inaccurate `Defs`/`Uses` on privileged ops would be high impact because these instructions often communicate via implicit registers and flags. There are also many mode-split encodings and EVEX-promoted alternates that can drift.
- Study notes: read by functional block rather than top-to-bottom. The file shows LLVM’s pattern for modeling privileged instructions: explicit side effects, mode predicates, and intrinsic-backed records only where frontend/builtin exposure exists.
