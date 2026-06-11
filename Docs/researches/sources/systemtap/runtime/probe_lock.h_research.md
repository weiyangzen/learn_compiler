# Research: sources/systemtap/runtime/probe_lock.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/probe_lock.h`
Another environment selector header, dispatching to `linux/probe_lock.h` or `dyninst/probe_lock.h`. It centralizes probe-lock ABI differences behind one include. Risk is minimal but there is no generic fallback path.
