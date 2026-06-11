# Research: sources/systemtap/testsuite/systemtap.exelib/uprobes_exe.c

Source group: `group-007669-fad796f0189e`
Grouped report: `Docs/researches/groups/group-007669-fad796f0189e_research.md`

## `sources/systemtap/testsuite/systemtap.exelib/uprobes_exe.c`
- Purpose: executable-side half of a uprobe/USDT test case.
- Important symbols/configuration: external `lib_main()`, volatile static `bar`, recursive `main_func(int foo)` marked `noinline`, empty `asm volatile` barrier to block optimization, and `STAP_PROBE1(test, main_count, foo)` to emit a statically defined probe.
- Dependencies: `sys/sdt.h` for USDT probe macros and the companion library implementation providing `lib_main`.
- Integration role: gives the testsuite an executable with a stable call pattern and an in-binary probe site, plus a transition into a shared-library probe path.
- Risks: recursion is controlled only by global state; not thread-safe; behavior is intentionally artificial and tuned for probe visibility rather than general reuse.
- Study notes: with `bar = 1` and `main_func(3)`, the test drives several recursive entries before falling into `lib_main()`, so probe consumers can observe repeated `main_count` firings in a predictable chain.
