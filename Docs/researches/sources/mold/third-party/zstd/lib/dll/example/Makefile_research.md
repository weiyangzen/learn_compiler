# Research: sources/mold/third-party/zstd/lib/dll/example/Makefile

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/dll/example/Makefile`
Purpose: builds example executables that link either against the zstd static library or DLL.

Important symbols/configuration:
- Path variables: `ZSTDDIR`, `LIBDIR`, `DLLDIR`.
- Warning-heavy `CFLAGS`; `CPPFLAGS` defines `XXH_NAMESPACE=ZSTD_`.
- Windows executable suffix handling via `EXT`.
- Targets:
  - `fullbench-lib`: links `fullbench.c datagen.c` with `$(LIBDIR)/libzstd_static.lib`.
  - `fullbench-dll`: same sources, but defines `-DZSTD_DLL_IMPORT=1` and links `$(DLLDIR)/libzstd.dll`.
  - `all`, `default`, `clean`.

Dependencies:
- Example sources `fullbench.c`, `datagen.c`.
- Prebuilt static library and DLL artifacts in sibling directories.

Integration role:
- Packaging/example build glue for consumers validating static vs DLL linkage.

Risks:
- Uses `.lib`/`.dll` naming even outside MSVC-specific toolchains; portability depends on compiler/linker accepting those artifacts.
- `clean` recipe has a redundant leading `@` before `echo` line formatting; harmless but slightly odd.

Study notes:
- This file is about consumer linkage configuration, not core compression logic.
