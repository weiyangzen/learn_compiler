# Research: sources/perfetto/protos/perfetto/trace/android/inputmethodservice/softinputwindow.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/inputmethodservice/softinputwindow.proto`
Purpose: minimal persisted subset of `SoftInputWindow`. Key symbols: reserved legacy fields 1-5 and `window_state = 6`. Dependencies: self-contained. Integration role: nested component of IME service dump. Risks/study: large reserved gap suggests historical shrinkage; consumers should not assume absent old properties can return under same field numbers.
