# Research: sources/perfetto/tools/find_scan_roots.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/find_scan_roots.py`
Purpose: derive minimal directory scan roots from SELinux-labeled filesystem listings. Important symbols are the tree `Node` class with `Find`, `__iter__`, and `Mark`, plus `BuildTree` parsing `label path` lines from stdin. Dependencies are only argparse/sys and the exact stdin format described in the header comment. Integration role: offline helper for narrowing filesystem scans to roots covering requested SELinux labels. Risks: it assumes labels always split with the desired component at index 2 and that paths are absolute and space-safe after the first separator.
