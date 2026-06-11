# Research: sources/systemtap/interactive-notebook/isystemtap/stap_kernel.py

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/isystemtap/stap_kernel.py`
Purpose: ipykernel-based kernel implementation exposing SystemTap as a Jupyter language kernel. Important symbols are `SystemtapKernel`, `do_execute`, `do_complete`, `do_shutdown`, rich-output helpers (`display`, `print`, `write`, `error`), `_formatter`, and `format_message`; dependencies are `ipykernel`, `ipywidgets` comm plumbing, logging, and `stap_jobjects`. Integration role: it is the control-plane entrypoint that turns cell execution requests into `JCell.execute()` calls and manages widget communications. Risks/study notes: it asserts `ipykernel > 6.12` because it depends on cell IDs, mutates `sys.stdout.write`, and its completion support is intentionally shallow outside magic/namespace handling.
