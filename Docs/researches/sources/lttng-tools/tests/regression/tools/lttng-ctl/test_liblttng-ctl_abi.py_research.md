# Research: sources/lttng-tools/tests/regression/tools/lttng-ctl/test_liblttng-ctl_abi.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/lttng-ctl/test_liblttng-ctl_abi.py`
- Purpose: compares the built `liblttng-ctl.so` ABI against a stored XML reference.
- Important symbols: `test_abi_diff()`, `abidw_command`, `abidiff_command`, `abi_ref/{version}/{machine}/abi.xml`, and `lttng-ctl.suppr`.
- Dependencies: `abidw`, `abidiff`, `gcc` for machine triplet discovery, and the built shared library under `src/lib/lttng-ctl/.libs`.
- Integration role: guards public ABI stability of `liblttng-ctl`.
- Risks: path construction for `suppressions_path` mixes `Path` and string formatting in a slightly odd way; `abidiff.returncode` bitmask semantics are hard-coded; skips entirely if reference XML is absent.
- Study note: the symlink target name is used to infer the library version directory.
