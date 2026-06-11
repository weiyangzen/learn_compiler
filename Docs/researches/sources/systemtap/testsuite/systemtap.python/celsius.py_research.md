# Research: sources/systemtap/testsuite/systemtap.python/celsius.py

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.python/celsius.py`
Small Python script for Python-probe coverage. `celsius_to_farenheit` intentionally allocates tuple/list/set/dict locals before returning a string conversion, giving the tracer diverse local objects plus global `aglobal9`; `main` handles argv parsing and prints a formatted line. Risks/study: misspelled “farenheit” is preserved in identifiers/output, and the script is designed for inspectable runtime state more than robust CLI behavior.
