# Research: sources/llvm-project/llvm/utils/lit/setup.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/setup.py`
Legacy setuptools entrypoint for packaging/installing `lit`. It imports package metadata from `lit`, reads `README.rst`, discovers packages, and exposes console script `lit = lit.main:main`. Risk: mutates cwd/sys.path at import time to support out-of-tree invocation.
