# Research: sources/sysprof/src/libsysprof/sysprof-subprocess-output.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-subprocess-output.c`
Purpose: instrument that runs an auxiliary command and stores its stdout into the capture as file data during a selected recording phase. Important symbols/config: properties for `command-argv`, `command-environ`, `command-cwd`, `stdout-path`, and `phase`; shared `sysprof_subprocess_output_record_fiber()` used by `prepare`, `record`, or `augment`; `add_process_output_as_file()` captures stdout as UTF-8 and writes gzip-compressed file chunks. Dependencies: `SysprofRecordingPhase`, GSubprocess async communicate, libdex promise wrapping, recording file-data helper. Integration: side-channel evidence collection tool for embedding command output into captures. Risks/study notes: visible launch code never applies `command_cwd`, so that property is currently inert; stdout capture assumes UTF-8 text, not arbitrary binary output; header declares `sysprof_subprocess_output_new()` but no implementation is visible in this subset.
