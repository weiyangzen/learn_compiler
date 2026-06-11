# Research: sources/llvm-project/llvm/lib/TargetParser/LoongArchTargetParser.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/LoongArchTargetParser.cpp`
- Defines canonical LoongArch feature and arch tables from `.def` data, validates arch/feature names, expands architecture names into feature lists, and supplies default arch names for 32/64-bit modes.
- Integration role is front-end/back-end normalization for LoongArch `-march`/`-mcpu`; the special-cased legacy-style names like `la64v1.0` and `la32v1.0` are worth studying because they bypass the main table-driven path.
