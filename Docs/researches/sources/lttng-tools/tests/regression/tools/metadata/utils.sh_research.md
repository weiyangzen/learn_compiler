# Research: sources/lttng-tools/tests/regression/tools/metadata/utils.sh

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/metadata/utils.sh`
- Purpose: small shell helpers for metadata-oriented tests.
- Important symbols: `get_env_value_ctf2()` delegates to `extract_ctf_2_prop.py`; `iso8601_to_lttng_dir_datetime()` rewrites `YYYY-MM-DDTHH:MM...` into the directory timestamp style.
- Dependencies: `$TESTDIR/utils/extract_ctf_2_prop.py` and Bash parameter expansion.
- Integration role: utility layer used by metadata/rotation tests.
- Risks: timezone trimming assumes a fixed trailing `-HHMM`-like suffix length; function name/comment say “tomorrow” nowhere here, just formatting.
- Study note: these helpers are narrow and format-specific.
