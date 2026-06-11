# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassDefinitionDumper.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassDefinitionDumper.cpp`
- Pretty-prints a class/struct/union definition summary plus layout/padding information.
- Important symbols: `start(const PDBSymbolTypeUDT&)`, `start(const ClassLayout&)`, `prettyPrintClassIntro`, `prettyPrintClassOutro`; it delegates interior layout rendering to `PrettyClassLayoutGraphicalDumper`.
- Dependencies: `ClassLayout`, UDT/base/function PDB symbols, padding math via `APFloat`, and global pretty options.
- Integration role: higher-level presentation layer for class inspection in `llvm-pdbutil`, combining declaration-like syntax with physical layout diagnostics.
- Risks / study notes: base-class printing skips indirect virtual bases in the intro list. Padding percentages are based on total class size, so very small types can show sensitive ratios.
