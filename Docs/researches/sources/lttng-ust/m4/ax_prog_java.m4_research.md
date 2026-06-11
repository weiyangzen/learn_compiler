# Research: sources/lttng-ust/m4/ax_prog_java.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_prog_java.m4`
Purpose: locate a Java VM and validate it. It searches `kaffe` then `java`, optionally under `JAVAPREFIX`, errors if missing, and calls `AX_PROG_JAVA_WORKS`. Integration role is the root of the project’s legacy Java toolchain detection stack. Risk: the candidate list is historically dated and may not reflect modern runtimes beyond `java`.
