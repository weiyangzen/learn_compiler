# Research: sources/sysprof/src/libsysprof-capture/tests/test-capture.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/test-capture.c`
- Purpose: broad end-to-end regression test for `libsysprof-capture` writer/reader behavior across most frame types, file persistence, reset/skip, splicing, and `save_as()`.
- Important symbols/config: `test_reader_basic()` exercises maps, build-id maps, timestamps, exits, processes, forks, counter define/set chunking, jitmaps, samples, raw file chunks, overlays, allocation events, and equality of saved capture files; `copy_into()` validates `SysprofCaptureJitmapIter`.
- Dependencies/integration: uses `sysprof-capture.h`, private capture/platform helpers, GLib test APIs, temp on-disk `.syscap` files, `sysprof_memfd_create()`, and environment-provided `G_TEST_SRCDIR` for stable file-content tests.
- Risks/study notes: strong coverage of wire-format sequencing assumptions; notable ABI checks include build-id map string packing, counter-set chunk packing (`8 per chunk` comment), JIT address mark semantics, and raw sample stack preservation.
