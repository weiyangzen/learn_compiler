# Research: sources/mold/third-party/zstd/zlibWrapper/examples/example_original.c

Source group: `group-007455-a76e74455861`
Grouped report: `Docs/researches/groups/group-007455-a76e74455861_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/examples/example_original.c`
Purpose: upstream zlib sample program kept as a reference baseline. It shows the intended original API usage before wrapper adaptations.

Important symbols/configuration:
- Includes plain `zlib.h`.
- Original sample payloads are smaller: `hello[] = "hello, hello!"`, `dictionary[] = "hello"`.
- Runs the full zlib suite including `test_flush()` and `test_sync()` unconditionally.

Dependencies:
- Standard zlib API and C runtime only.

Integration role:
- Acts as a reference artifact for wrapper-port changes rather than part of wrapper logic itself.
- Useful for diff-based verification of what the zstd wrapper had to change to preserve buildability and partial behavior.

Risks:
- If maintained independently from upstream zlib example revisions, it can become a stale baseline.
- It may tempt readers to assume full wrapper compatibility where `example.c` explicitly documents exceptions.

Study notes:
- Main value is historical/comparative: include path, payload changes, and `inflateSync` expectation differ from the wrapper version.
- The wrapper version broadens output expectations and runtime checks to account for non-zlib backend behavior.
