# Research: sources/systemtap/runtime/uidgid_compatibility.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/uidgid_compatibility.h`
- Purpose: compatibility layer for kernels with and without `kuid_t`/`kgid_t`.
- Important symbols: `KUIDT_INIT()`/`KGIDT_INIT()` devolve to plain casts on older kernels, otherwise include `<linux/cred.h>` and `<linux/uidgid.h>`.
- Dependencies/config: keyed by `STAPCONF_LINUX_UIDGID_H`.
- Integration role: lets transport/procfs/debugfs ownership-setting code compile across old and new credential APIs.
- Risks/study notes: old-kernel fallback erases type distinction, so callers must avoid assuming strong uid/gid typing.
