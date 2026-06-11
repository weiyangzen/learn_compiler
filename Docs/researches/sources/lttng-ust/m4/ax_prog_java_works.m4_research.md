# Research: sources/lttng-ust/m4/ax_prog_java_works.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_prog_java_works.m4`
Purpose: verify that the chosen Java VM can run a trivial program and that a Java compiler exists. It may invoke `AX_PROG_JAVAC`, writes `Test.java`, compiles it, runs it with `-classpath .`, caches `ac_cv_prog_java_works`, and aborts on failure. Integration role is end-to-end sanity checking for Java execution. Risk: it depends on write access to the build directory and on `CLASSPATH` behavior not interfering.
