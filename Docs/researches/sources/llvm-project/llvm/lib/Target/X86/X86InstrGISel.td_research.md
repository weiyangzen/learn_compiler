# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrGISel.td

Source group: `group-006623-1f10fd2918dd`
Grouped report: `Docs/researches/groups/group-006623-1f10fd2918dd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrGISel.td`

Purpose: this TableGen file defines a small set of X86-specific GlobalISel generic pseudo opcodes and explicitly maps them to existing SelectionDAG/X86ISD nodes via `GINodeEquiv`.

Important symbols/configuration:
- `class X86GenericInstruction : GenericInstruction { let Namespace = "X86"; }` establishes the X86 namespace wrapper for GISel-specific generic instructions.
- `G_FILD`: load integer-from-memory into FP/x87-style domain; `mayLoad = true`, no side effects.
- `G_FIST`: store FP/integer conversion result to memory; `mayStore = true`, no side effects.
- `G_FNSTCW16` and `G_FLDCW16`: store/load 16-bit x87 control word; both marked `hasSideEffects = true`, reflecting control-state mutation/observation.
- `G_WRAPPER_RIP`: RIP-relative address wrapper for PIC global access, stated as the GlobalISel equivalent of `X86ISD::WrapperRIP`.
- Node equivalences:
  - `G_FILD` -> `X86fild`
  - `G_FIST` -> `X86fp_to_mem`
  - `G_FNSTCW16` -> `X86fp_cwd_get16`
  - `G_FLDCW16` -> `X86fp_cwd_set16`
  - `G_WRAPPER_RIP` -> `X86WrapperRIP`

Dependencies:
- Uses LLVM GlobalISel TableGen classes such as `GenericInstruction` and `GINodeEquiv`.
- Depends on preexisting X86 DAG node names (`X86fild`, `X86fp_to_mem`, `X86fp_cwd_get16`, `X86fp_cwd_set16`, `X86WrapperRIP`) defined elsewhere.
- Operand classes (`type0`, `ptype0`, `ptype1`) come from shared GISel/TableGen typing infrastructure rather than being defined here.

Integration role:
- Acts as a thin compatibility layer so X86-specific operations that do not fit pure generic MIR ops still participate in GlobalISel pipelines.
- Keeps target pseudo definitions separate from the larger instruction corpus for organization, while allowing legalization/selection code to refer to stable GISel opcodes that correspond to established SelectionDAG semantics.

Risks:
- Small surface area, but metadata matters: incorrect `mayLoad`/`mayStore`/`hasSideEffects` flags would mislead GlobalISel analyses and scheduling.
- `G_WRAPPER_RIP` is semantically simple but PIC/addressing correctness depends on its downstream handling; this file only declares the wrapper, not its legality rules.
- The file assumes exact semantic correspondence between GISel pseudos and the mapped X86 nodes; any drift elsewhere would make these `GINodeEquiv` mappings misleading.

Study notes:
- This file is best read as a declaration bridge, not a behavior implementation.
- The most informative parts are the memory/side-effect flags and the `GINodeEquiv` lines, because they reveal which X86-specific concepts currently need dedicated GISel opcodes.
