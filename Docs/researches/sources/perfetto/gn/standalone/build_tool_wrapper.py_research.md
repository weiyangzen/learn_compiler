# Research: sources/perfetto/gn/standalone/build_tool_wrapper.py

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/standalone/build_tool_wrapper.py`
Python wrapper for invoking compiled tools from GN actions, supporting `--chdir`, `--stamp`, `--path`, stdout/stderr suppression, and a `--noop` fast path. It runs the requested command with modified environment, optionally touches a stamp file on success, and reports PATH/execution errors. Integration role is generic action plumbing for non-Python build tools; risk is low, though the error message references `workdir` instead of `args.chdir`, which looks like a small bug in the failure path.
