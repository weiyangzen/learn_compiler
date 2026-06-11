# Research: sources/perfetto/src/trace_processor/importers/common/args_translation_table.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/args_translation_table.cc`
Purpose: translates selected raw args into richer/human-readable args during import.

Important symbols/configuration:
- Constructor interns all known translation keys once.
- `NeedsTranslation` delegates to `KeyIdAndTypeToEnum`.
- `TranslateArgs` streams a compact arg set through translation rules: Chrome histogram/user-event/performance-mark/study hashes, view class-name deobfuscation, and Mojo native-symbol-derived method metadata.
- Mojo translation accumulates `mapping_id` and `rel_pc`, then emits either derived method/interface strings or raw fallback args.

Dependencies/integration:
- Uses `TraceStorage` for interning translated strings.
- Depends on `DeobfuscationMappingTable` and a native-symbol map keyed by `(MappingId, rel_pc)`.

Risks/study notes:
- Translation is partial by design: unrecognized args pass through unchanged.
- Mojo method extraction is string-format dependent (`_Sym::IPCStableHash`, optional `()` suffix); upstream symbol format changes would silently degrade output.
- For class-name translation only `flat_key` is matched, not `key`, which is intentional for structured-array paths.
