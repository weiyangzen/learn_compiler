# Research: sources/perfetto/gn/standalone/hash_file.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/hash_file.py`
- Minimal Python 3 utility that prints the first 16 hex chars of a SHA-256 over a file’s bytes. It is designed to fold file content changes into compiler command lines.
- Integration point is sanitizer ignorelist hashing in GN to invalidate `ccache` when flag-referenced files change. Risks: no argument validation or error handling; whole file is read into memory at once.
