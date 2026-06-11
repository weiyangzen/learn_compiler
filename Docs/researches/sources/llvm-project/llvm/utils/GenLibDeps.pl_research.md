# Research: sources/llvm-project/llvm/utils/GenLibDeps.pl

Source group: `group-007273-61e102f40701`
Grouped report: `Docs/researches/groups/group-007273-61e102f40701_research.md`

## `sources/llvm-project/llvm/utils/GenLibDeps.pl`
- Purpose: Perl utility that inspects LLVM static/shared libraries and object files with `nm`/`ranlib`, then emits either flat dependency text or HTML plus Graphviz `.gif` dependency graphs.
- Important symbols/configuration: flags `-flat`, `-why`, `-perobj`, `-perobjincl`; tool discovery via `NM`, `RANLIB`, `which nm`, `which dot`; library/object selection via regexes over directory contents. `gen_one_entry` is the main dependency-emission routine.
- Dependency extraction model: in non-`PEROBJ` mode it builds `%libdefs` and `%objdefs` from global definitions, then scans undefined symbols to infer which library/object satisfies each reference. In `PEROBJ` mode it first expands archive contents to per-object provenance and records inter-object edges in `%objdeps`.
- Integration role: this is offline analysis/build tooling, not runtime LLVM code. Output is meant to refresh documentation like `UsingLibraries.html` and generate `libdeps.gif` / `objdeps.gif`.
- Risks/study notes: heavily shell-dependent and platform-fragile. It assumes GNU-ish `nm`, `sed`, `sort`, `uniq`, `which`, and `dot`; fallback code exists for odd `sed`/`nm -u` output but parsing is still brittle. Path-to-subdirectory rewrites for archive names are hardcoded and inconsistent (`Core -> IR` in one block, `Core -> VMCore` in another), which is worth checking historically rather than assuming correctness.
