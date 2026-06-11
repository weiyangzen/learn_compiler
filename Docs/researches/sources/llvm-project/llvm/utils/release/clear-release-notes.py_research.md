# Research: sources/llvm-project/llvm/utils/release/clear-release-notes.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/clear-release-notes.py`
- Purpose: resets release notes files to their corresponding `*Template.txt` contents when trunk versioning advances.
- Key symbols/config: `process_file()` maps `ReleaseNotes.rst/.md` to `<stem>Template.txt`; `files_to_update` lists the clang, clang-tools-extra, flang, lld, and llvm release-note paths.
- Dependencies / risks / study notes: minimal `argparse` + `pathlib` script; default source root is inferred from `__file__`; overwrites files unconditionally, so missing or stale templates are the main failure mode.
