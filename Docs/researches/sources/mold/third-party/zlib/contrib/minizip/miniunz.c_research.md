# Research: sources/mold/third-party/zlib/contrib/minizip/miniunz.c

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/miniunz.c`
- Purpose: command-line unzip/list demo built on `unzip.h`.
- Important symbols: `do_list`, `do_extract_currentfile`, `do_extract`, `do_extract_onefile`, `makedir`, `change_file_date`, and command-line options `-e/-x/-v/-l/-o/-p/-d`.
- Dependencies/config: uses `unz*` APIs, platform-specific directory/time handling, optional Win32 I/O callbacks via `fill_win32_filefunc64A`, and large-file stdio macros.
- Integration role: sample consumer of the unzip library showing listing, extraction, password support, and Zip64-aware opening.
- Risks: filename sanitization is weak and ad hoc; the code strips leading `/` and `.` but still rewrites paths based on embedded `..` patterns imperfectly; interactive overwrite prompts use `scanf`; many operations print and continue rather than structuring recoverable errors.
- Study notes: good reference for the public unzip API sequence: open archive, query file info, open current file, stream contents out, close current file, advance.
