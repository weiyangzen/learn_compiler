# Research: sources/mold/third-party/zstd/lib/common/portability_macros.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/portability_macros.h`
- Purpose/role: macro-only portability and feature-detection header shared by C and assembly. It defines `__has_*` compatibility shims, sanitizer detection, BMI2 static/dynamic dispatch flags, assembly enablement gates, symbol-hiding helpers, and CET end-branch macros.
- Risks/study notes: because this header must remain C/ASM-safe, it only encodes decisions, not logic. `DYNAMIC_BMI2` and `ZSTD_ENABLE_ASM_X86_64_BMI2` are especially important for understanding why some optimized codepaths or assembly objects are compiled at all.
