# Research: sources/mold/src/lto.h

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/lto.h`

- Purpose: local declaration of the GNU gold-style linker plugin ABI types/enums used by mold’s LTO bridge.
- Important symbols/configuration:
  - status/tag/version enums (`PluginStatus`, `PluginTag`, `PluginApiVersion`, `PluginLinkerAPIVersion`);
  - `PluginTagValue`, `PluginInputFile`, `PluginSection`, `PluginSymbol`;
  - symbol classification/resolution enums (`LDPK_*`, `LDPV_*`, `LDST_*`, `LDPR_*`);
  - callback typedefs (`OnloadFn`, `ClaimFileHandler`, `AllSymbolsReadHandler`, etc.).
- Dependencies: `../lib/integers.h`; platform-specific fd type uses `HANDLE` on MinGW and `int` otherwise.
- Integration role: shared ABI contract between `lto-unix.cc`/`lto-win32.cc` and external linker plugins.
- Risks: `PluginSymbol` layout is ABI-sensitive, especially the endian-dependent byte fields and pointer/int unions; any mismatch with the plugin’s expectations will break LTO interop.
- Study notes: this is not mold-internal protocol design; it mirrors an external plugin API.
