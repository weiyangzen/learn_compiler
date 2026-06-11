# Research: sources/lttng-ust/m4/ax_try_compile_java.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_try_compile_java.m4`
Purpose: compile arbitrary Java snippets during configure. It requires `AX_PROG_JAVAC`, emits a temporary `Test.java` with optional `import`, compiles it, and executes caller-provided success/failure actions. Integration role is the low-level Java probe primitive used by class-detection macros. Risk: generated source is simplistic and assumes the tested code fits inside a single `Test` class body.
