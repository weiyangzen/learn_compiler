# Research: sources/llvm-project/llvm/tools/llvm-objdump/MachODump.h

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/MachODump.h`
- Purpose: Mach-O-specific public surface for `llvm-objdump`, covering option parsing, Mach-O input dispatch, dSYM lookup, relocation string formatting, and printers for headers, load commands, unwind info, dyld tables, and export/rebase/bind views.
- Important symbols: `parseMachOOptions`, `parseInputMachO(...)`, `getMachODSymObject`, `getMachORelocationValueString`, `FunctionStartsMode`, plus many `extern` globals (`Bind`, `DyldInfo`, `UniversalHeaders`, `ArchFlags`, `DisSymName`, `FunctionStartsType`) that act as cross-file runtime configuration.
- Dependencies: LLVM option parsing (`llvm::opt::InputArgList`), object model types (`MachOObjectFile`, `MachOUniversalBinary`, `RelocationRef`, `Binary`), and `MemoryBuffer` ownership for dSYM side-loading.
- Integration role: included by `llvm-objdump.cpp`; that file sets/reads these globals, routes Mach-O-only CLI modes through `parseInputMachO`, and invokes the printers after generic dumping.
- Risks: heavy use of mutable global state makes ordering and reuse delicate; the header exposes many toggles without encapsulation, so mode interactions are enforced elsewhere rather than at the API boundary.
- Study notes: treat this as the Mach-O subsystem boundary; implementation details live elsewhere, but this file shows which operations are first-class and which CLI flags materially affect Mach-O behavior.
