# Research: sources/perfetto/protos/perfetto/metrics/android/camera_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/camera_metric.proto`
Small aggregated camera memory-pressure metric exposing min/max/avg of combined GCA/cameraserver/HAL RSS plus DMA. Standalone schema. Study note: comments explicitly document simplifying assumptions and “latest process wins” behavior, which are critical for interpreting the output.
