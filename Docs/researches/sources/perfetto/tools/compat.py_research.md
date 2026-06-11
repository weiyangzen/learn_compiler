# Research: sources/perfetto/tools/compat.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/compat.py`
Purpose: tiny Python 2/3 compatibility shim. Important symbols are fallbacks for `quote`, `urlretrieve`, `xrange`, `basestring`, and dict iter helpers `itervalues`/`iteritems`. Dependencies are standard-library modules only. Integration role: shared legacy support layer for older scripts. Risk: it preserves compatibility patterns that are obsolete in Python-3-only environments, but the file is intentionally minimal.
