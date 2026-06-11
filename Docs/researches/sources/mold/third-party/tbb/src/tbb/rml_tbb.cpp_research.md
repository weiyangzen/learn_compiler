# Research: sources/mold/third-party/tbb/src/tbb/rml_tbb.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/rml_tbb.cpp`
- Purpose: TBB-side dynamic loader for the external RML server library and symbols.
- Important symbols/config: `RML_SERVER_NAME` selects `irml`/`libirml` filename by OS and debug mode; `CLIENT_VERSION = 2`; `FACTORY::open/close/make_server` load `__RML_open_factory`, `__RML_close_factory`, `__TBB_make_rml_server`, and `__TBB_call_with_my_server_info`, using weak symbols when available.
- Dependencies/integration/risk: depends on `rml_tbb.h`, `dynamic_link.h`, and weak-symbol support macros. It is the runtime boundary between TBB and the resource manager implementation. Risk areas are dynamic-link failure (`st_not_found`), platform filename mismatches, and implicit ABI assumptions around function signatures/version compatibility.
