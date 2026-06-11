# Research: sources/mold/third-party/zlib/contrib/iostream2/zstream_test.cpp

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/iostream2/zstream_test.cpp`
- Purpose: smoke test and usage example for `zstream.h` binary string serialization and ASCII formatted output.
- Important symbols: writes three strings with `out < ...`, reads them back via `read_string()` and `operator>`, then reopens the gzip file and writes formatted text with manipulators like `setw`, `setfill`, `setprecision`.
- Dependencies/config: depends on legacy iostream2 headers (`iomanip.h`) and the contrib `zstream.h` API.
- Integration role: demo-only validation for the nonstandard operators and `read_string()` allocation behavior.
- Risks: `void main()` is non-standard; `char* g = "Goodbye";` is invalid in modern C++; no assertions, only console output; leaks/ownership are manual and only partially cleaned up.
- Study notes: demonstrates that `ozstream` supports both raw binary payloads and later text emission to the same `.gz` file, but by reopening it rather than mixing formats in one stream session.
