# Research: sources/perfetto/protos/perfetto/trace/android/user_list.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/user_list.proto`
Purpose: snapshot of Android user accounts. Key symbols: `AndroidUserList.UserInfo {type, uid}` and `error`. Dependencies: self-contained. Integration role: adds multi-user context to traces. Risks/study: `error` is numeric and undocumented beyond “Error number,” so consumer-side meaning must come from producer context.
