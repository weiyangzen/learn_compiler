# Research: sources/llvm-project/llvm/tools/llvm-readobj/COFFImportDumper.cpp

Source group: `group-007214-3f01a1598020`
Grouped report: `Docs/researches/groups/group-007214-3f01a1598020_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/COFFImportDumper.cpp`

Purpose: dumps standalone COFF import library files (`.lib` import stubs), not general COFF object/PE images.

Important symbols/configuration:
- `dumpCOFFImportFile(const COFFImportFile *File, ScopedPrinter &Writer)`: only entry point.
- Reads `coff_import_header` and prints import `Type` (`code`/`data`/`const`) plus `Name type` (`ordinal`, `name`, `noprefix`, `undecorate`, `export as`).
- Prints `Export name` only when the import is not ordinal-based.
- Iterates `File->symbols()` and prints each symbol name with `cantFail(Sym.printName(OS))`.

Dependencies:
- `COFFImportFile` abstraction from `llvm/Object/COFFImportFile.h`.
- COFF constants from `llvm/BinaryFormat/COFF.h`.
- `ScopedPrinter` for output formatting.

Integration role:
- This is a specialized dump path alongside the larger COFF dumper, used when `llvm-readobj` is pointed at an import library container rather than a normal object/image.
- It exposes the compact metadata that matters for import stubs: imported symbol naming/decoration policy and the synthetic archive symbols.

Risks:
- Switches assume header enum values are known; there is no explicit default/unknown rendering path.
- `cantFail` on symbol name printing makes symbol-name retrieval an assertion-like hard failure rather than recoverable reporting.

Study notes:
- This file is intentionally narrow; it is a good reference for the minimal surface area of `COFFImportFile`.
- Compare its header decoding with `COFFDumper::printCOFFImports()` to see the distinction between import-library metadata and imports embedded in PE images.
