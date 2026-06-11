# Research: sources/sysprof/src/preload/gconstructor.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/preload/gconstructor.h`
- Portability macros for constructor/destructor support across GCC, MSVC, and SunPro compilers.
- Important configuration surface: `G_HAS_CONSTRUCTORS`, pragma-requiring variants, and wrapper generation for MSVC CRT section registration.
- Integration role: lets preload collectors self-initialize on library load without manual entry points.
- Study note: if none of the compiler branches match, constructors are unsupported and dependent code must handle that separately.
