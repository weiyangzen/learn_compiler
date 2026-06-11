# Research: sources/lttng-tools/extras/bindings/swig/python/tests/run.sh

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/bindings/swig/python/tests/run.sh`
Thin shell wrapper that runs `python tests.py`. Its only dependency is a working `python` on `PATH`, not specifically `python3`. Risk: interpreter ambiguity versus the project’s broader Python 3 preference.
