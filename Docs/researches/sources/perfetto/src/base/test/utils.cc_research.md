# Research: sources/perfetto/src/base/test/utils.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/utils.cc`
Implements `GetTestDataPath`, which resolves test assets relative to the current executable directory with a fallback to the provided path. Dependencies are executable-dir and file-existence helpers. Risk/study note: path resolution is heuristic (`../../` then same dir then raw path), so build layout changes can silently alter which file is found.
