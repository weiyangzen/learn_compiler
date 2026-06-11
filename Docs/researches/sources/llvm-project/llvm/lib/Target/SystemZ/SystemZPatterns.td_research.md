# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZPatterns.td

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZPatterns.td`

- Purpose: provides higher-level reusable pattern templates (`multiclass`/`class`) that convert common SystemZ instruction idioms into concise TableGen pattern definitions.
- Important symbols/configuration: `SXU`, `SXB`, `ZXB` cover 32-to-64 sign/zero-extended register forms; `RMWI`/`RMWIByte` model byte-sized read-modify-write memory ops; `InsertMem` models insertion via memory loads; `StoreGR64*` and `CondStores64` handle low-32-bit stores and conditional store sequences; `MVCLoadStore`, `BinaryLoadStore`, `BlockLoadStore` encapsulate block-memory peepholes; `CompareZeroFP`, `BinaryRRWithType`, `FPConversion`, `FPMinMax` abstract frequent scalar/vector patterns.
- Dependencies: directly consumes fragments and register classes defined elsewhere, especially `SystemZOperators.td` (`z_anyextloadi8`, `mvc_store`, `block_and1`, `z_select_ccmask`, `z_any_fcmp`) and target register/addressing abstractions (`GR32`, `GR64`, `subreg_l32`, `bdaddr12only`, `pcrel32`, `TypedReg`).
- Integration role: this file is not a standalone instruction map; it is a pattern-factory layer used by instruction-definition files to avoid repeating tricky operand-shape logic and special addressing/masking cases.
- Risks: templates bake in assumptions about subregister extraction, immediate width coercion (`UIMM8`, `imm32zx4`), and store/load shapes. Misuse can generate legal-looking but semantically wrong patterns, especially for commuted store/select forms and block-peephole memory alias assumptions.
- Study notes: useful to understand backend style rather than target semantics. When reading instruction files, resolve these templates mentally back into explicit `Pat<...>` rules so you can see the exact DAG shape being matched.
