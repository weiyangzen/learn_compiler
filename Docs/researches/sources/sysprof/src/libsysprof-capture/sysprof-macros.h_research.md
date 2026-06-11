# Research: sources/sysprof/src/libsysprof-capture/sysprof-macros.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-macros.h`
- Purpose: public portability/attribute/static-assert macro layer.
- Important symbols/configuration: `SYSPROF_GNUC_CHECK_VERSION`, `SYSPROF_STATIC_ASSERT`, integer constant helpers, `SYSPROF_BEGIN_DECLS`/`END_DECLS`, `SYSPROF_INTERNAL`, branch prediction macros, and `SYSPROF_PRINTF`.
- Dependencies/integration: foundational header used nearly everywhere, especially by public API headers and packed-format assertions.
- Risks/study notes: `SYSPROF_INT64_CONSTANT` and `SYSPROF_UINT64_CONSTANT` appear name-swapped with respect to signedness suffixes (`ULL` vs `LL` / `UL` vs `L`), though visible usages are mostly positive constants so the damage may be limited. This file is central to compiler portability decisions.
