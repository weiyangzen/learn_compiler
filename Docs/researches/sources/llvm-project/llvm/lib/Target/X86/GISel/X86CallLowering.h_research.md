# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86CallLowering.h

Source group: `group-006610-055497c4d081`
Grouped report: `Docs/researches/groups/group-006610-055497c4d081_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86CallLowering.h`
Purpose: declaration of the x86 GlobalISel call lowering entry point.

Important symbols:
- `class X86CallLowering : public CallLowering`.
- Overrides: `lowerReturn`, `lowerFormalArguments`, `lowerCall`, `canLowerReturn`.

Dependencies:
- Includes `llvm/CodeGen/GlobalISel/CallLowering.h`.
- Forward-declares `X86TargetLowering`.

Integration role:
- Thin interface layer used by the target to plug x86-specific ABI lowering into the GlobalISel pipeline.

Risks and study notes:
- No policy lives here; all meaningful behavior is in the `.cpp`.
- Use this header mainly to locate the override surface and call-lowering responsibilities.
