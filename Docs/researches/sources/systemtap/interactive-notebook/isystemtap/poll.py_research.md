# Research: sources/systemtap/interactive-notebook/isystemtap/poll.py

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/isystemtap/poll.py`
Purpose: fork of `jupyter-ui-poll` adapted for a non-IPython interactive model, allowing long-running notebook work to keep processing kernel/UI events. Important symbols are `KernelWrapper`, `ui_events`, `with_ui_events`, iterator wrappers, and `run_ui_poll_loop`; dependencies include `asyncio`, `IPython.get_ipython`, `zmq`, `tornado`, and `jupyter_ui_poll._async_thread`. Integration role: `stap_jobjects.py` uses it to keep widget controls responsive while `stap` subprocesses run. Risks/study notes: it monkey-patches kernel `execute_request` handlers and relies on ipykernel internals, so version sensitivity is high.
