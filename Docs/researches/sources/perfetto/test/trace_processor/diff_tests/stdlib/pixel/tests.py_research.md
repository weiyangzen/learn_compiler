# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/pixel/tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/pixel/tests.py`
- Purpose/integration: minimal end-to-end test for `pixel.camera`, parsing an atrace-style slice name into `pixel_camera_frames` fields such as `node`, `port_group`, `frame_number`, and `cam_id`.
- Risks/study notes: behavior is regex/string-format driven, so this is brittle to trace text formatting changes; still, it clearly documents the expected canonical form for camera frame labels.
