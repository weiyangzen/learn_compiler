# Research: sources/perfetto/protos/perfetto/trace/android/view/inputmethod/inputmethodmanager.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/inputmethod/inputmethodmanager.proto`
Purpose: minimal `InputMethodManager` client-side snapshot. Key symbols: current ID, fullscreen mode, display, active/served state, served view strings. Dependencies: self-contained. Integration role: one nested component in IME client traces. Risks/study: served view identities are raw strings and may be unstable across producer versions.
