# Research: sources/mold/third-party/zstd/lib/libzstd.pc.in

Source group: `group-007446-d637ecc465ea`
Grouped report: `Docs/researches/groups/group-007446-d637ecc465ea_research.md`

## `sources/mold/third-party/zstd/lib/libzstd.pc.in`
- Purpose: `pkg-config` template for downstream consumers of libzstd.
- Important symbols/configuration: placeholders `@PREFIX@`, `@EXEC_PREFIX@`, `@INCLUDEDIR@`, `@LIBDIR@`, `@VERSION@`, `@LIBS_MT@`, and `@LIBS_PRIVATE@` are substituted at install/configure time. The consumer-facing outputs are `Libs`, `Libs.private`, and `Cflags`.
- Dependencies: external template substitution machinery from the build/install system; no code-level dependencies.
- Integration role: advertises how external projects should compile and link against the built library, including optional multithreading link flags via `@LIBS_MT@`.
- Risks: if template substitution is wrong, consumers will mis-detect include paths, version, or transitive link flags. `@LIBS_MT@` appears in both `Libs` and `Cflags`, so packaging needs to ensure that expansion is intentional and harmless for compilers.
- Study notes: this file is intentionally minimal metadata; it carries no feature-selection logic itself.
