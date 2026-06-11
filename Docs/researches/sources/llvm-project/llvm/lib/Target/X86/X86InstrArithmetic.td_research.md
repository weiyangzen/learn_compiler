# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrArithmetic.td

Source group: `group-006621-ccd28b89b71d`
Grouped report: `Docs/researches/groups/group-006621-ccd28b89b71d_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrArithmetic.td`

Purpose: central TableGen definition file for scalar integer arithmetic on X86. It defines real opcodes, pseudo-ops, EVEX/NDD/NF variants, scheduling metadata, and a large amount of selection/DAG pattern glue for arithmetic semantics.

Important symbols/configuration:
- `LEA*` and `PLEA*` define address-generation instructions plus pseudos that block optimizer deletion.
- `Mul`, `Div`, `IMul*`, `IMULZU*` multiclasses generate width-specific register/memory/immediate forms, with explicit implicit-register `Defs`/`Uses` for `AL/AX/EAX/RAX`, `DX/EDX/RDX`, and `EFLAGS`.
- `Inc/Dec`, `Neg/Not`, and the generic `ArithBinOp_RF`, `ArithBinOp_RFF`, `ArithBinOp_F` multiclasses generate most binary arithmetic families (`ADD/SUB/AND/OR/XOR/ADC/SBB/CMP/TEST`).
- Predicate splits like `NoNDD`, `HasNDD`, `HasNDDI`, `In64BitMode`, `UseIncDec`, `HasBMI`, `HasEGPR` control instruction availability and encoding families.
- Relocation-immediate pattern multiclasses (`*_relocImm_Pats`) wire special immediate operand kinds into normal arithmetic encodings.

Dependencies/integration:
- Heavily depends on shared X86 TableGen infrastructure: generic instruction classes (`I`, `RI`, `UnaryOp*`, `BinOp*`, `ITy`), register classes, memory operand types, scheduling resources (`WriteALU`, `WriteIMul*`, `WriteDiv*`), and SDNodes such as `X86add_flag`, `X86cmp`, `X86adc_flag`.
- Integrates directly with instruction selection by attaching `Pat` patterns and with later scheduling/itineraries via `SchedRW`.
- `X86InstrAsmAlias.td` consumes many of these concrete instruction names for user-facing asm aliases.

Risks:
- The file is very variant-dense; adding a new arithmetic form requires keeping legacy, EVEX, NF, NDD, memory, immediate, and 64-bit gating consistent.
- Many semantics rely on accurate implicit `Defs`/`Uses` and `EFLAGS` modeling; mistakes here can silently break register allocation or flag-dependent transforms.
- Several sections use ordering-sensitive patterns and comments explicitly call this out, so rearranging defs can change selection quality.

Study notes:
- Read it as layered generation: small helper classes -> multiclasses -> concrete `defm` families -> special-case `Pat` rules.
- The three generic arithmetic multiclasses are the main abstraction boundary for understanding how most add/sub/logic instructions are produced.
- `LEA`, `MULX`, `ANDN`, `ADCX/ADOX` are useful “special cases” showing how the backend models instructions that do not fit the generic arithmetic templates.
