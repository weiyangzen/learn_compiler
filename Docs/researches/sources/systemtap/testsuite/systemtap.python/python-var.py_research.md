# Research: sources/systemtap/testsuite/systemtap.python/python-var.py

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.python/python-var.py`
Coverage script that instantiates many Python value categories for variable-introspection tests. It defines `ret0`, class `xqueue`, numerous globals (`g_none`, `g_type`, `g_bool`, numeric/string/container/callable objects, `zip`, file handle, `Ellipsis`), and mirrors most of them as locals in `main`, with Python-2-only `xrange` branches. Study notes: version-gated behavior is the point here, so object repertoire matters more than control flow; probe consumers must tolerate Python 2/3 differences.
