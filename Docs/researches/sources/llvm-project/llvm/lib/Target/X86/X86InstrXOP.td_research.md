# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrXOP.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrXOP.td`
- Purpose: defines AMD XOP vector instructions and their SelectionDAG mappings.
- Important symbols/config: reusable multiclasses for 2-op, 3-op, 4-op, immediate, and mixed memory/register forms (`xop2op`, `xop3op`, `xop4op`, `xopvpcom`, `xop_vpermil2`, etc.). Concrete families include `VPHSUB*`, `VPHADD*`, `VFRCZ*`, `VPROT*`, `VPSHA*`, `VPSHL*`, `VPMAC*`, `VPCOM*`, `VPPERM`, `VPCMOV`, `VPERMIL2*`.
- Dependencies: built atop `IXOP`, `IXOPi8`, `IXOPi8Reg`, VEX/XOP marker classes, vector scheduling resources, and many intrinsic or DAG operators (`int_x86_xop_*`, `rotl`, `X86vpsha`, `X86vpcom`, `X86vpermil2`).
- Integration role: this file is both encoding database and optimization hook. It defines real XOP instructions and adds pattern rules for higher-level vector idioms such as masked select (`VPCMOV`) or rotate-by-variable/immediate.
- Risks: operand-ordering is complex because many instructions are 3- or 4-source with asymmetric memory forms and disassembler-only reverse encodings. Several comments explicitly note limitations, e.g. missing TableGen patterning for one memory form. These are high-maintenance definitions.
- Study notes: start with the helper multiclasses, not the concrete defs. The recurring `rr/rm/mr/rrr/rrm/rmr` naming scheme is the key to navigating the file.
