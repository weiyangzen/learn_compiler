# Research: sources/lttng-ust/m4/ax_prog_javac_works.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_prog_javac_works.m4`
Purpose: verify that the selected Java compiler can compile a trivial source file. It caches `ac_cv_prog_javac_works`, writes `Test.java`, invokes `$JAVAC $JAVACFLAGS`, and errors on failure. Integration role is compiler sanity checking reused by higher-level Java macros. Risk: no runtime verification; it only proves bytecode generation.
