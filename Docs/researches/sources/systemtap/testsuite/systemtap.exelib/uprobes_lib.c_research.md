# Research: sources/systemtap/testsuite/systemtap.exelib/uprobes_lib.c

Source group: `group-007669-fad796f0189e`
Grouped report: `Docs/researches/groups/group-007669-fad796f0189e_research.md`

## `sources/systemtap/testsuite/systemtap.exelib/uprobes_lib.c`
- Purpose: library-side helper for the uprobe/USDT test case.
- Important symbols/configuration: volatile static `foo`, recursive `lib_func(int bar)` marked `noinline`, optimization barrier via empty asm, and `STAP_PROBE1(test, func_count, bar)` for the library probe; `lib_main()` seeds `foo` and starts the recursion.
- Dependencies: `sys/sdt.h`; intended to be linked with the executable test in `uprobes_exe.c`.
- Integration role: exposes a second probe site in a separate binary object so tests can verify library uprobes/USDT behavior in addition to executable-local probes.
- Risks: same artificial recursion/global-state pattern as the executable helper; designed for deterministic probe emission, not reusable library semantics.
- Study notes: together with `uprobes_exe.c`, this creates a two-stage test path: executable probe hits first, then library probe hits after `lib_main()` is invoked.
