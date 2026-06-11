# Research: sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table.cc`
Purpose: stores and resolves Java class/member deobfuscation mappings, optionally by package/version.

Important symbols/configuration:
- `AddClassTranslation` inserts per-package class mapping and records the first package as `default_package_id_`.
- `TranslateClass` has overloads with and without explicit package.
- `TranslateMember` resolves member names inside a translated class.

Dependencies/integration:
- Used by `ArgsTranslationTable` for deobfuscating `android_view_dump` class names.

Risks/study notes:
- Default-package fallback is intentionally lossy when multiple package ids exist; the first inserted package wins for package-less lookups.
- Duplicate class insertion returns `false` rather than merging.
