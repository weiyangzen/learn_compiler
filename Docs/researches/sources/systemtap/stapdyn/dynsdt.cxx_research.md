# Research: sources/systemtap/stapdyn/dynsdt.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/dynsdt.cxx`
- Standalone example/testing tool that scans ELF SDT notes in mapped objects and injects Dyninst snippets into discovered probe points.
- `split_sdt_args()` parses the encoded SDT argument string into `(size, expression)` pairs; parsing is permissive and string-based.
- `find_sdt()` uses libelf/GElf to locate `.stapsdt.base`, `.probes`, and `SHT_NOTE` `stapsdt` notes, then converts note addresses into file-relative offsets suitable for Dyninst `fileOffsetToAddr`.
- `instrument_sdt()` resolves a probe offset to `BPatch_point`s, builds a `printf` call snippet, and optionally increments the SDT semaphore via a `BPatch_variableExpr`.
- `main()` validates Dyninst runtime/SELinux setup, creates the target process, scans each `BPatch_object`, instruments all discovered SDT points, then waits for process termination.
- Integration role: not the main `stapdyn` engine, but a concrete consumer of `dynutil` and Dyninst APIs useful for experimentation and ABI understanding.
- Risks/study notes: assumes `printf` exists and `findFunction("printf")` returns at least one result; heavy `warnx` logging suggests debug/demo orientation rather than hardened production behavior.
