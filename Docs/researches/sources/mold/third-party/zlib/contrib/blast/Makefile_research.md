# Research: sources/mold/third-party/zlib/contrib/blast/Makefile

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/blast/Makefile`
- Tiny build/test driver for the `blast` contribution, which targets PKWare DCL decompression rather than mainline zlib.
- Important symbols/config: `blast` target compiles `blast.c` with `-DTEST`, `test` pipes `test.pk` through the tool and compares against `test.txt`, `clean` removes the binary/object.
- Dependencies/integration: self-contained contrib build, not obviously wired into the main zlib build here.
- Risks/study notes: assumes local test fixtures and a direct `cc` invocation; useful mainly as an example harness for `blast.c`.
