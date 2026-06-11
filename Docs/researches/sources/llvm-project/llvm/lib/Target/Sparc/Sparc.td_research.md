# Research: sources/llvm-project/llvm/lib/Target/Sparc/Sparc.td

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/Sparc.td`
- Purpose: root TableGen description for the SPARC target: features, processors, parser/writer settings, and included register/instruction/calling-convention/schedule descriptions.
- Important configuration: ISA feature hierarchy (`FeatureV9`, `Feature64Bit`, `FeatureV8Plus`, VIS/UA/OSA/Crypto, LEON features), tuning bits, register-reservation features, `SparcAsmParser`/variant settings, processor definitions, and `Target`/`AsmWriter` declarations.
- Dependencies/integration: drives almost every generated `.inc` file in this backend, including asm matcher/writer, register info, disassembler tables, searchable tables, and subtarget info.
- Risks: processor definitions encode ABI/ISA capability combinations that downstream code assumes are coherent; comments note placeholder LEON processor feature sets and subtle V8/V9/V8+ semantics.
- Study notes: this is the best starting point for understanding feature gating and how target CPUs map to backend behavior.
