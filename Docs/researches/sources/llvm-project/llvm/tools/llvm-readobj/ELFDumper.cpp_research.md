# Research: sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp/chunk-ce26103fb6bc-00001-of-00002_research.md` |
| 2 | 262144-332080 | `Docs/researches/chunks/sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp/chunk-ce26103fb6bc-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ce26103fb6bc-00001-of-00002`

## `sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp`

**Purpose:** Implements the ELF-specific backend for `llvm-readobj`/`llvm-readelf` style dumping. This chunk covers object setup, dynamic table parsing, symbol/version lookup, relocation printing, section/program header dumping, hash tables, MIPS GOT/PLT support, notes, memtag metadata, SFrame display, dependent libraries, and part of stack-size/callgraph support.

**Important symbols and structure:**
- `ELFDumper<ELFT>` is the core templated dumper over ELF class/endianness. It owns references to `ELFObjectFile<ELFT>` and `ELFFile<ELFT>`, caches key sections (`.symtab`, `.dynsym`, `.gnu.version*`, `.llvm_addrsig`), dynamic regions, hash tables, and section-index extension tables.
- `GNUELFDumper`, `LLVMELFDumper`, and `JSONELFDumper` specialize output style. `createELFDumper()` selects one from `opts::Output`.
- `DynRegionInfo` models dynamic-table-discovered byte ranges and validates size/entity-size/file bounds before exposing typed arrays.
- `Relocation<ELFT>` normalizes `Rel` and `Rela`, including MIPS64 little-endian type/symbol extraction and optional addends.
- `RelSymbol<ELFT>`, `GroupSection`, `FunctionCallgraphInfo`, and `MipsGOTParser<ELFT>` are local data carriers for relocation targets, section groups, call graph metadata, and MIPS ABI tables.
- Many `EnumEntry` tables map ELF constants to display names for headers, machines, OSABI, section flags, program headers, symbol flags, dynamic flags, notes, and architecture-specific e_flags.

**Dependencies:**
- Heavy use of LLVM object APIs: `llvm/Object/ELF.h`, `ELFObjectFile.h`, `ELFTypes.h`, `SFrameParser.h`, `StackMapParser.h`, relocation helpers.
- Uses `ScopedPrinter`, `formatted_raw_ostream`, `DataExtractor`, `Expected/Error`, `ArrayRef`, `SmallVector`, `DenseMap`, `BitVector`, and target attribute parsers.
- Architecture-specific support is visible for ARM EHABI, AArch64 attributes/memtag/PAuth, AMDGPU metadata, Hexagon/MSP430/RISCV attributes, MIPS ABI/GOT/PLT, LoongArch, CUDA/NVPTX, x86 GNU properties, and core-note formats.

**Integration role:**
- This file bridges generic `ObjDumper` virtual operations to ELF-specific readers and output formats.
- Constructor scans section headers to prime caches, then calls `loadDynamicTable()` and `parseDynamicTable()` so later print operations can use dynamic strings, symbols, relocations, version data, and hash tables.
- GNU output attempts to match GNU `readelf` formatting closely, including field widths, section flag letters, relocation tables, version sections, and program header mapping.
- LLVM/JSON dumpers share the same ELF parsing layer but override rendering methods.

**Notable implementation details:**
- Dynamic-table discovery reconciles `PT_DYNAMIC` and `SHT_DYNAMIC`, warns on disagreement, prefers valid `PT_DYNAMIC`, and tolerates broken section entry sizes by using expected entry size.
- `dynamic_table()` truncates at the first `DT_NULL` while preserving malformed trailing bytes from affecting normal dumps.
- Dynamic symbol size can be derived from `DT_HASH.nchain`; unsupported nonstandard 8-byte SysV hash entries on S390/Alpha are rejected.
- Symbol names include demangling if `opts::Demangle` is enabled and append GNU version suffixes for dynamic symbols.
- RISC-V vendor relocations are stateful: `R_RISCV_VENDOR` records a vendor symbol and the immediately following matching custom relocation may be renamed.
- Hash histogram code detects SysV hash chain cycles with `BitVector`.
- Notes have pretty-printers for GNU, Android memtag, FreeBSD, AMD/AMDGPU, LLVM OpenMP offload, and `CORE` `NT_FILE`.
- AArch64 memtag dumping combines dynamic tags, Android notes, and `SHT_AARCH64_MEMTAG_GLOBALS_DYNAMIC` descriptor decoding.

**Risks and edge cases:**
- Many paths operate on raw pointers into mapped file data; correctness depends on repeated explicit bounds checks. `DynRegionInfo`, hash validators, string table checks, and note parsers mitigate this.
- Several paths use `cantFail`/`unwrapOrError`; in malformed-object cases these are only safe when earlier validation guarantees correctness. MIPS static GOT and some section-name accesses are examples to inspect carefully.
- `forEachRelocationDo()` leaves `SymTab` uninitialized for RELR-like sections before passing `nullptr`; current control flow handles this, but it is a fragile pattern.
- GNU hash symbol printing indexes `Values[SymIndex - GnuHash.symndx]`; malformed buckets are partly guarded, but this area is sensitive to out-of-range tables.
- State for RISC-V vendor relocations is stored on the dumper (`CurrentRISCVVendorSymbol/Offset`), so ordering assumptions matter across relocation iteration.
- This is a partial file; declarations for many overrides are visible, but not all implementations are included in this chunk.

**Study notes:**
- Start with `ELFDumper` construction, `loadDynamicTable()`, and `parseDynamicTable()` to understand how runtime ELF metadata is cached.
- Then follow one output path, e.g. `GNUELFDumper::printRelocations()` → `ELFDumper::printRelocationsHelper()` → `forEachRelocationDo()` → `printReloc()` → `printRelRelaReloc()`.
- For ABI-specific behavior, MIPS GOT/PLT and AArch64 memtag are the densest examples in this chunk.
- Error handling is intentionally warning-oriented: malformed ELF input should usually produce partial output plus warnings rather than aborting the whole dump.

### Chunk 2: `chunk-ce26103fb6bc-00002-of-00002`

## `sources/llvm-project/llvm/tools/llvm-readobj/ELFDumper.cpp`

This chunk implements a large part of ELF-specific output for `llvm-readobj`, with parallel output styles for GNU-like text, LLVM structured text, and JSON. It focuses on stack size metadata, MIPS ABI/GOT/PLT reporting, ELF headers, sections, symbols, relocations, dynamic tables, notes, call graph metadata, basic block address maps, linker options, dependent libraries, and address-significance data.

Important symbols and behavior:

- `ELFDumper<ELFT>::printFunctionStackSize`, `printStackSize`, `printNonRelocatableStackSizes`, and `printRelocatableStackSizes` decode `.stack_sizes`.
  - Non-relocatable files read function addresses directly.
  - Relocatable files pair `.stack_sizes` with relocation sections via `Obj.getSectionAndRelocations`.
  - CREL relocations are explicitly warned as unsupported here.
  - Uses `DataExtractor` and ULEB128 decoding for stack sizes.
- `GNUELFDumper<ELFT>::printStackSizes` and `LLVMELFDumper<ELFT>::printStackSizes` share the same lower-level decoding but emit different formats.
- `printMipsGOT`, `printMipsPLT`, and `printMipsABIFlags` emit MIPS-specific ABI, GOT, and PLT state.
  - They depend on `MipsGOTParser<ELFT>`, dynamic symbols, dynamic string tables, and `.MIPS.abiflags`.
- `LLVMELFDumper<ELFT>::printFileHeaders` prints ELF identity, type, machine, offsets, flags, and section/program header metadata.
  - Contains target-specific flag decoding for MIPS, AMDGPU, RISC-V, SPARC, AVR, LoongArch, Xtensa, and CUDA.
- `printGroupSections`, `printSectionHeaders`, `printSymbols`, `printSymbol`, and `printSymbolSection` handle section and symbol presentation.
  - Section-symbol mapping uses `.symtab`, string tables, and `SHT_SYMTAB_SHNDX` data.
- Relocation output flows through `printRelocations`, `printRelocationSectionInfo`, `printRelRelaReloc`, `printExpandedRelRelaReloc`, and `printDefaultRelRelaReloc`.
  - JSON forces expanded relocation form by overriding default printing.
- Dynamic output is split between LLVM-style and JSON-style implementations.
  - `LLVMELFDumper::printDynamicTable` emits formatted rows.
  - `JSONELFDumper::printDynamicTable` emits structured entries plus auxiliary fields for names, libraries, paths, and flags.
- LLVM metadata sections handled here include:
  - `SHT_LLVM_CALL_GRAPH_PROFILE` via `printCGProfile`.
  - `SHT_LLVM_CALL_GRAPH` via `printCallGraphInfo`.
  - `SHT_LLVM_BB_ADDR_MAP` via `printBBAddrMaps`.
  - `SHT_LLVM_LINKER_OPTIONS` via `printELFLinkerOptions`.
  - `.llvm_addrsig` equivalent through `printAddrsig`.
- Note handling is centralized in `LLVMELFDumper<ELFT>::printNotes`.
  - GNU, Android, FreeBSD, AMD, AMDGPU, LLVM OpenMP offload, and core `NT_FILE` notes have custom pretty-printers.
  - Unknown or unhandled notes fall back to raw descriptor bytes.

Dependencies visible in the chunk:

- LLVM ELF object APIs: `ELFFile<ELFT>`, `Elf_Shdr`, `Elf_Sym`, `Elf_Dyn`, `Elf_Phdr`, relocation ranges, symbol tables, section contents, and version metadata APIs.
- LLVM support utilities: `Expected`, `Error`, `SmallVector`, `ArrayRef`, `StringRef`, `Twine`, `DataExtractor`, `ScopedPrinter`, `DictScope`, `ListScope`, `MapVector`.
- Target/ABI enum tables such as `ElfSymbolTypes`, `ElfMachineType`, `ElfHeaderMipsFlags`, `ElfHeaderAMDGPUFlagsABIVersion*`, `ElfHeaderRISCVFlags`, and MIPS ABI flag tables.
- Helper routines not defined in this chunk but heavily integrated: `reportUniqueWarning`, `unwrapOrError`, `getRelocationResolver`, `forEachRelocationDo`, `getFullSymbolName`, `getStaticSymbolName`, `decodeBBAddrMap`, `processNotesHelper`, and note parsers.

Integration role:

This code is the output and decoding layer between raw ELF object structures and user-facing `llvm-readobj`/`llvm-readelf` views. The same parsed ELF data is rendered through different dumper subclasses:

- `GNUELFDumper` for GNU-compatible textual output.
- `LLVMELFDumper` for LLVM structured textual output.
- `JSONELFDumper` for machine-readable JSON.

The template parameter `ELFT` keeps the implementation shared across ELF class and endianness variants.

Risks and edge cases:

- Many paths intentionally warn and continue rather than fail, especially malformed optional metadata.
- `unwrapOrError`/`cantFail` are used in places where malformed objects may terminate dumping instead of producing recoverable warnings.
- Stack size decoding is sensitive to relocation validity, function-section matching, offset bounds, and ULEB128 correctness.
- CREL relocation sections for `.stack_sizes` are recognized but unsupported.
- Symbol section resolution can fail for invalid `SHN_XINDEX`/`SHT_SYMTAB_SHNDX` references.
- Call graph and BB address map output depends on relocation pairing and symbol lookup; missing relocations degrade output quality.
- Some output behavior differs intentionally between LLVM text and JSON, e.g. zero `st_other` fields and relocation formatting.

Study notes:

- Start with the stack size path to understand the shared dumper architecture: public printer methods dispatch into common `ELFDumper` helpers, while subclasses only customize entry formatting.
- Compare GNU, LLVM, and JSON implementations of MIPS GOT/PLT output to see how the same semantic data is rendered differently.
- `printFileHeaders` is a compact map of target-specific ELF flag policy.
- `printNotes` is a useful example of layered parsing: identify owner/type, try a specialized decoder, then fall back to raw bytes.
- For malformed-object behavior, track when code uses `reportUniqueWarning` versus `unwrapOrError` or `cantFail`; that distinction controls whether dumping continues.
