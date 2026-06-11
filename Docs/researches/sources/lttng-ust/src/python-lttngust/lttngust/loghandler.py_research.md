# Research: sources/lttng-ust/src/python-lttngust/lttngust/loghandler.py

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/python-lttngust/lttngust/loghandler.py`
Purpose: `logging.Handler` subclass that forwards Python log records into the native UST Python agent shared library. Important symbols: `_Handler`, `_LIB_NAME = liblttng-ust-python-agent.so.<soname>`, `emit()` calling `py_tracepoint`; deps: `logging`, `ctypes`, generated `__soname_major__`. Integration role: actual emission hook attached/removed by `agent.py` in response to session daemon enable/disable commands; risk/study note: native library load happens in handler construction and `emit()` passes raw encoded fields without local exception handling.
