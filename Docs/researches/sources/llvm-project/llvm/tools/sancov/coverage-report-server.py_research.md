# Research: sources/llvm-project/llvm/tools/sancov/coverage-report-server.py

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/sancov/coverage-report-server.py`
Purpose: experimental HTTP server for browsing `.symcov` JSON coverage reports against source files.  
Important symbols/deps: `SymcovData` computes per-file percentages and per-line CSS classes; `ServerHandler.do_GET` serves index and file pages; depends on `http.server`, `socketserver`, `json`, `urllib`, and filesystem access.  
Integration/risk/study notes: coverage state is preloaded globally into the handler class, making the server simple but single-dataset/single-process oriented; path handling uses normalized relative paths under `srcpath`, and UI rendering is raw HTML string templating with basic escaping.
