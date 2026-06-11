# Research: sources/mold/third-party/tbb/src/tbb/def/win32-tbb.def

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/def/win32-tbb.def`
- Purpose: Windows 32-bit `.def` export file with MSVC-decorated symbol names.
- Important contents: decorated exports for runtime services grouped by source file; exception exports list `what()` overrides rather than RTTI/vtable symbols used on ELF/Mach-O.
- ABI detail: names encode 32-bit calling/signature conventions, including `I`/`H`-sized parameters and `PAX`-style pointers.
- Integration role: defines the DLL export table used by linkers and downstream import libraries.
- Risks: decorated names are compiler- and signature-sensitive; any source-level prototype change requires synchronized `.def` updates.
