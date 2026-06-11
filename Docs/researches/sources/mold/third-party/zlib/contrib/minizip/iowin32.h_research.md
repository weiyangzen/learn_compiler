# Research: sources/mold/third-party/zlib/contrib/minizip/iowin32.h

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/iowin32.h`
- Purpose: declarations for the Win32 callback table fillers.
- Important symbols: `fill_win32_filefunc`, `fill_win32_filefunc64`, `fill_win32_filefunc64A`, `fill_win32_filefunc64W`.
- Dependencies/config: requires `<windows.h>` and Minizip callback types from previously included headers.
- Integration role: small public bridge so sample tools or embedding code can switch Minizip from stdio-backed callbacks to native Win32 callbacks.
- Risks: header itself does not include `ioapi.h`, so include order matters; Windows-only.
- Study notes: the narrow API surface reflects that all real logic lives in `iowin32.c`.
