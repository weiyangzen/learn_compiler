# Research: sources/lttng-tools/tests/utils/parse-callstack.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/parse-callstack.py`
Purpose: post-process Babeltrace CLI output lines containing recorded callstack contexts and assert presence of expected functions.

Important symbols/configuration: `addr2line()` resolves userspace addresses to function names with inlining expansion; `extract_user_func_names()` parses `callstack_user`; `extract_kernel_func_names()` bisects `/proc/kallsyms` addresses for `callstack_kernel`; regexes `user_cs_rexp` and `kernel_cs_rexp` extract the context array from a single Babeltrace text line; `main()` chooses `--kernel` or `--user EXE`.

Dependencies/integration: depends on external `addr2line`, readable `/proc/kallsyms`, and Babeltrace CLI text formatting. This is tooling around symbol resolution rather than tracing itself.

Risks: regexes are brittle against output format changes; `if sys.argv[argc] in "--kernel"` / `in "--user"` uses substring membership rather than equality and can misclassify short inputs; kernel symbol lookup picks the nearest lower symbol without validating range; only the first stdin line is considered.

Study notes: this script is ABI/tooling relevant because it assumes stable address-to-symbol mapping and specific non-PIE testapp build behavior.
