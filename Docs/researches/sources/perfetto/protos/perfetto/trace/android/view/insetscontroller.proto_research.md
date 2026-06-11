# Research: sources/perfetto/protos/perfetto/trace/android/view/insetscontroller.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/insetscontroller.proto`
Purpose: snapshot of `InsetsController`. Key symbols: `state` plus repeated animation controls. Dependencies: imports `insetsstate.proto` and `insetsanimationcontrolimpl.proto`. Integration role: client-side insets/IME visibility debugging. Risks/study: controller behavior is distributed across generic state and per-animation objects.
