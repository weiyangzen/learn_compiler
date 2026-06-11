# Research: sources/sysprof/src/libsysprof/sysprof-mount-namespace-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mount-namespace-private.h`
Purpose: declares the internal mount-namespace container and translation API. Important symbols: `sysprof_mount_namespace_add_device()`, `add_mount()`, `copy()`, and `translate()`. Dependencies: private mount and mount-device headers. Integration: this is the path-rewriting layer used by symbolization/process mapping code when binaries live inside other mount namespaces. Study note: `translate()` returns `char **`, so callers must handle multiple candidates, especially overlay cases.
