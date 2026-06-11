# Research: sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table.h`
Purpose: declaration of the per-package deobfuscation mapping store.

Important symbols/configuration:
- `PackageId` is `(package_name, version_code)` with custom hash.
- Internal structure is nested: package -> obfuscated class -> `{deobfuscated_class_name, members}`.
- Comment notes current fallback to `default_package_id_` because arguments do not yet carry package version.

Dependencies/integration:
- Uses `StringId` for all class/member names, keeping storage interned.

Risks/study notes:
- The header comment explicitly flags an incomplete design around package-version-aware arguments.
- Behavior depends on insertion order for default package resolution.
