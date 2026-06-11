# Research: sources/sysprof/src/sysprof/sysprof-recording-pad.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-recording-pad.c`
Purpose: modal-ish recording progress window shown while a capture is running, with stop support and automatic opening of the finished recording. Important symbols: `constructed()` holds the application and starts `sysprof_recording_wait_async()`; close request triggers `sysprof_recording_stop_async()` once; wait callback shows an error dialog on failure or reopens the capture from duplicated FD via `sysprof_window_open_fd()`. Dependencies: `SysprofRecording`, `SysprofApplication`, `SysprofRecordingTemplate`, window-opening helpers, Adwaita dialogs. Integration role: runtime bridge between active profiler session and post-capture analysis window. Risks/study notes: failed stop/wait path uses deprecated message dialog APIs; `closed` flag prevents duplicate stop requests.
