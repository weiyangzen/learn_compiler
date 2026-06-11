# Research: sources/perfetto/protos/third_party/statsd/shell_data.proto

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/statsd/shell_data.proto`
Purpose: manual local copy of the statsd shell data payload schema.

Important symbols/configuration: `ShellData` is very small: repeated raw `atom` bytes and matching `timestamp_nanos`. Package is `perfetto.proto` (singular), unlike `shell_config.proto`’s `perfetto.protos`.

Dependencies/integration: comments say it must exactly match `perfetto.protos.StatsdAtom` expectations.

Risks/study notes: the package-name mismatch with neighboring files is easy to overlook and may matter for descriptor lookups or generated bindings. Structural alignment between `atom` and `timestamp_nanos` is implied, not enforced.
