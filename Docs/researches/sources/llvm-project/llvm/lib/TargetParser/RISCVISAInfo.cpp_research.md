# Research: sources/llvm-project/llvm/lib/TargetParser/RISCVISAInfo.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/RISCVISAInfo.cpp`
- Core RISC-V ISA-string parser and normalizer: parses `rv32/rv64` strings and profiles, validates extension versions, expands implications/combinations, computes vector length metadata, prints supported/enabled extensions, and derives default ABI.
- Key symbols are `parseArchString`, `parseNormalizedArchString`, `checkDependency`, `updateImplication`, `updateCombination`, `toFeatures`, and `computeDefaultABI`; this is high-risk logic because many ISA rules are encoded as procedural compatibility/implication checks, including experimental extension gating and composite extensions like `g`, `zce`, `zca`, `zcd`, and vector-length constraints.
