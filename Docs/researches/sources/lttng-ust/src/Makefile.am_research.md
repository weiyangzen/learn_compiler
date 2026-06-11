# Research: sources/lttng-ust/src/Makefile.am

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/Makefile.am`
Purpose: top-level source subtree composition. It always descends into `common` and `lib`, and conditionally into `python-lttngust` behind `ENABLE_PYTHON_AGENT`. Integration role is Automake orchestration for the source build graph. Study note: this file only defines directory-level structure, so most build semantics live in child `Makefile.am` files.
