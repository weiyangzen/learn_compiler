# Research: sources/sysprof/src/libsysprof/sysprof-util.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-util.c`
- Implements `sysprof_get_proc_file_bytes()`, returning a `DexFuture` containing `GBytes`.
- Important behavior: local mode uses `dex_file_load_contents_bytes()`, remote mode calls `org.gnome.Sysprof3.Service.GetProcFile` and wraps returned `GVariant` bytes into a `GBytes` with custom lifetime management.
- Risks/study notes: remote path assumes returned data is NUL-terminated and uses `strlen(contents)`, so it is suited to text proc files rather than arbitrary binary data.
