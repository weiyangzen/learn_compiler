# Research: sources/llvm-project/llvm/tools/obj2yaml/obj2yaml.h

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/obj2yaml/obj2yaml.h`
Purpose: shared declarations for all `obj2yaml` format backends and DWARF dumping helpers.  
Important symbols/deps: `enum RawSegments`, declarations for `coff2yaml`, `elf2yaml`, `macho2yaml`, `minidump2yaml`, `xcoff2yaml`, `wasm2yaml`, `archive2yaml`, `offload2yaml`, `dxcontainer2yaml`, plus `dumpDebug*` helpers.  
Integration/risk/study notes: this header defines the tool’s extension surface; adding a new format means declaring it here and implementing it in a separate TU.
