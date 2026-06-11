# Research: sources/sysprof/src/libsysprof/sysprof-document-dbus-message.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-dbus-message.c`
Frame subtype for embedded D-Bus traffic that lazily decodes a `GDBusMessage` from the stored blob and then proxies fields like serials, sender, interface, member, signature, and printable form. It is careful about blob length before decoding, but malformed blobs simply yield `NULL`, and the doc comment for `dup_message()` disagrees with behavior because the function returns a new ref.
