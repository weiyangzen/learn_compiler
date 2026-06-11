# Research: sources/systemtap/python/setup.py

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/python/setup.py`
- Purpose: setuptools build definition for the `HelperSDT` Python package and its `_HelperSDT` extension module.
- Important symbols: custom `EggInfoCommand` and `InstallEggInfoCommand` redirect egg metadata into the build directory for VPATH builds; `Extension("HelperSDT._HelperSDT", ["HelperSDT/_HelperSDT.c"])`.
- Dependencies: `setuptools`, standard setuptools command classes, filesystem path handling via `os`.
- Integration role: this is the build backend invoked from autotools make rules to compile/install the Python helper package.
- Risks: assumes setuptools command internals (`distribution.command_obj["build"]`) and legacy egg-info/install flows; no explicit include/library dirs are declared here, so it relies on `CFLAGS` injected by make.
- Study notes: the VPATH-specific egg-info relocation is the main custom behavior; otherwise packaging metadata is straightforward.
