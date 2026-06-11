# Research: sources/perfetto/python/tools/trace_processor.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/trace_processor.py`
Purpose: tiny launcher shim for the `trace_processor_shell` prebuilt, designed to work when executed as a script or piped through bash/python.

Important symbols/configuration: `BASH_FALLBACK` embeds a bash-to-python trampoline. Main body imports `TRACE_PROCESSOR_SHELL_MANIFEST` and calls `run_perfetto_prebuilt`.

Dependencies/integration: depends on the Perfetto prebuilts subsystem.

Risks/study notes: no local logic beyond delegation; behavior is fully defined by the prebuilt launcher.
