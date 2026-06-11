# Research: sources/llvm-project/llvm/tools/opt-viewer/optpmap.py

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/optpmap.py`
Purpose: small multiprocessing helper that provides parallel `map` with a simple progress counter.  
Important symbols/deps: globals `_current`/`_total`, `_init`, `_wrapped_func`, `pmap`; depends on `multiprocessing` and `sys.stdout`.  
Integration/risk/study notes: `optrecord` and `opt-viewer` use this for parallel parse/render work; the wrapper always calls `func(argument, filter_)`, so call signatures are constrained to that convention.
