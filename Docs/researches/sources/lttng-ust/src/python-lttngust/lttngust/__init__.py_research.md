# Research: sources/lttng-ust/src/python-lttngust/lttngust/__init__.py

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/python-lttngust/lttngust/__init__.py`
Purpose: package initializer exposing version metadata and eagerly starting the agent side effects. Important symbols: `__version__`, `__soname_major__`, `import lttngust.agent`; deps: generated `version.py`. Integration role: importing the package immediately creates daemon threads and registers the application per the comment; risk/study note: import-time side effects are deliberate and can surprise code that only expected metadata access.
