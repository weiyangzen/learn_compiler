# Research: sources/sysprof/src/libsysprof/sysprof-jitmap-symbolizer.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-jitmap-symbolizer.c`
- Purpose: symbolizer for synthetic JIT map addresses embedded in the capture.
- Key symbols: `Jitmap { address, name }`; async `prepare` loads all `SysprofDocumentJitmap` entries, interns names, sorts by address; `symbolize()` fast-paths by `(address & 0xFFFF) - 1` before falling back to `bsearch`.
- Dependencies/integration: depends on document jitmap frames, document string interning, timsort, and the base symbolizer API.
- Risks/study notes: fast-path assumes JIT addresses are monotonic low-numbered IDs under the `0xE...` encoding; fallback search preserves correctness, but the heuristic is tightly coupled to current jitmap address generation.
