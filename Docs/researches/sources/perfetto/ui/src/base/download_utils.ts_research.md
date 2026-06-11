# Research: sources/perfetto/ui/src/base/download_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/download_utils.ts`
- Purpose: browser file download helper supporting either File System Access API or anchor/object-URL fallback.
- Important symbols: `download`, `downloadUrl`, internal `createUrl`, `FilePickerOptions`, ambient declarations for `showSaveFilePicker`.
- Dependencies: local `exists`, DOM `Blob/File`, `URL`, `document`, `window`.
- Integration role: centralizes export/save flows and bridges modern picker UX with older download behavior.
- Risks: picker path swallows all errors as “user cancel”; fallback relies on `document.body` and pop-up/download behavior; MIME inference is coarse.
- Study notes: uses `using` with a disposable object URL, so explicit resource management support matters here.
