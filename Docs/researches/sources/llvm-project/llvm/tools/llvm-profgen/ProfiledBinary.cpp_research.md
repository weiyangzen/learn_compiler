# Research: sources/llvm-project/llvm/tools/llvm-profgen/ProfiledBinary.cpp

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/ProfiledBinary.cpp`
- Purpose: loads binaries plus debug/probe metadata, disassembles code, builds address maps, symbolization helpers, function-range tables, probe decoding state, and context-size tracking used during profile generation.
- Important configuration: CLI flags here affect binary decoding and diagnostics, including `--show-disassembly-only`, `--show-source-locations`, `--load-function-from-symbol`, `--show-canonical-fname`, `--show-pseudo-probe`, `--use-dwarf-correlation`, `--dwp`, `--disassemble-functions`, and `--kernel`.
- Important symbols: `ProfiledBinary::load`, `checkPseudoProbe`, `decodePseudoProbe`, `disassemble`, `loadSymbolsFromDWARF`, `loadSymbolsFromSymtab`, `symbolize`, `computeInlinedContextSizeForFunc`, `loadSymbolsFromPseudoProbe`; helper types `BinarySizeContextTracker` and `InstructionPointer` are implemented here too.
- Core logic: `load()` opens ELF/COFF, determines preferred load addresses, imports DWARF and optionally symtab function ranges, optionally enables pseudo probes, disassembles executable text, infers prolog/epilog addresses, and records control-transfer structure for later unwinding/inference.
- Probe path: `decodePseudoProbe` filters probe data to profiled or requested functions, builds GUID/function-desc and address-to-probe maps, and optionally prepares top-level inline trees for post-inline size tracking.
- Symbolization path: `symbolize()` uses `LLVMSymbolizer` inline stacks and normalizes to `SampleContextFrameVector`; `getExpandedContext()` additionally compresses recursion and trims depth to align with CS profile keying.
- Dependencies: uses LLVM object-file, DWARF, PDB, MC disassembler, target registry, symbolizer, pseudo-probe, and profile APIs; interacts with `MissingFrameInferrer` and `ProfileGeneratorBase` for missing-frame recovery and discriminator normalization.
- Integration role: this file is the binary-analysis backbone for `llvm-profgen`; all address-based sample attribution flows through structures built here.
- Risks: correctness depends on matching DWARF, symtab, and pseudo-probe names/ranges; mismatches are common enough to have dedicated warning and fallback machinery. Address canonicalization for shared objects, non-text mmaps, and PIE/COFF layouts is easy to get wrong. Disassembly failures are tracked but partially tolerated via invalid-instruction ranges.
- Study notes: there are two separate “context” mechanisms here: symbolizer-derived source/inlining context and pseudo-probe-derived inline context. They converge into the same `SampleContextFrameVector` abstraction but have different fidelity and failure modes.
