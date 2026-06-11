# Research: sources/lttng-ust/m4/ax_try_run_java.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_try_run_java.m4`
Purpose: compile and run arbitrary Java snippets during configure. It requires both compiler and VM macros, builds `Test.java`, executes it, and dispatches success/failure actions. Integration role is runtime Java capability probing. Risk/study note: the template uses `include $1;` rather than Java `import`, which looks suspicious and suggests this macro is rarely exercised or legacy.
