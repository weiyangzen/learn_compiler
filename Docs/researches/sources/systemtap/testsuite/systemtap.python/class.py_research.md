# Research: sources/systemtap/testsuite/systemtap.python/class.py

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.python/class.py`
Python class/object-state test. `Account` exposes constructor, `deposit`, `withdrawal`, and `inquiry`; the `__main__` block mutates two instances and prints balances, giving probes class instances, bound methods, and attribute updates. Integration role is runtime object inspection; risk is minimal, but note the script uses straightforward mutable state rather than error-checked financial semantics.
