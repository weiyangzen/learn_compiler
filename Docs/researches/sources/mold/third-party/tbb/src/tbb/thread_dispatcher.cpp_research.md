# Research: sources/mold/third-party/tbb/src/tbb/thread_dispatcher.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/thread_dispatcher.cpp`
- Purpose: worker-thread dispatcher that brokers RML jobs into arenas that currently need workers.
- Important symbols/config: ctor creates RML server via `governor::create_rml_server`; manages priority lists of `thread_dispatcher_client`; key methods are `register_client`, `try_unregister_client`, `client_in_need`, `process`, `adjust_job_count_estimate`, `release`, `create_one_job`, `cleanup`, `acknowledge_close_connection`.
- Dependencies/integration/risk: depends on `threading_control`, governor, RML client/server APIs, and arena client wrappers. Integration role is central worker scheduling across multiple arenas. Risks: ABA avoidance for clients via `my_clients_aba_epoch`, potential races between client abandonment and demand changes, and shutdown behavior controlled by `my_join_workers`.
