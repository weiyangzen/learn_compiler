# Research: sources/sysprof/src/libsysprof/sysprof-document-task.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-task.c`
Implements `SysprofDocumentTask` as an abstract GObject with mutex-protected state, idle-batched property notifications, an internal `GCancellable`, and weak registration with `SysprofDocumentLoader`. A visible behavioral risk is that `sysprof_document_task_cancel()` cancels the cancellable but does not itself queue a `cancelled` property notification, so observers may miss that property change unless some other update happens.
