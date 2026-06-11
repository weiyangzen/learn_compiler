# Research: sources/systemtap/scripts/kprobes_test/is_probed.py

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/is_probed.py`
- Purpose: classifies probe results from a prior kprobe test run into passed, failed, untriggered, and unregistered lists.
- Important symbols/configuration: `parse_module_output()` parses `probe.out` lines using `: (-?\d+) (\S+)$`, then cross-references `probes.current`.
- Dependencies: Python 2 and config file paths.
- Integration role: post-processing utility for one batch of probe attempts.
- Risks/study notes: parser assumes syslog line formatting matches the regex; `dict.has_key()` marks this as Python 2-only.
