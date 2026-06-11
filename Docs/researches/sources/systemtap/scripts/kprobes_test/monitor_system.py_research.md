# Research: sources/systemtap/scripts/kprobes_test/monitor_system.py

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/monitor_system.py`
- Purpose: external watchdog that pings a remote test system and reboots/restarts it after repeated failures.
- Important symbols/configuration: loads a user-provided config defining `system_name` and `restart_cmds`; loops forever, counting ping failures and issuing restart commands after three consecutive misses.
- Dependencies: Python 2, `ping`, and whatever restart commands the operator configures.
- Integration role: companion automation for unattended kprobes crash testing on remote/virtual hardware.
- Risks/study notes: config is executed as Python code; restart policy is blunt and assumes ping failure means crash.
