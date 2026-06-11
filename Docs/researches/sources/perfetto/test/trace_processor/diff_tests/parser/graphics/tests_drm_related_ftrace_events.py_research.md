# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/tests_drm_related_ftrace_events.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/tests_drm_related_ftrace_events.py`
Purpose: regression coverage for DRM-related ftrace events imported as GPU-track and thread-track slices. Important cases are `drm_vblank_event`, `drm_vblank_event_delivered`, `drm_sched*`, and `drm_dma_fence*`, with args like seqno, ring, fence context, and fence seqno asserted from joined `args`. Dependencies are inline `TextProto` plus external DRM fixture files. Study note: the tests distinguish queue-side thread instants from device-side GPU slices, so track selection is part of the contract, not just slice names.
