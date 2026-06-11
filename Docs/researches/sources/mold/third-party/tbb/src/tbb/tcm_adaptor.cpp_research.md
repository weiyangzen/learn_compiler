# Research: sources/mold/third-party/tbb/src/tbb/tcm_adaptor.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/tcm_adaptor.cpp`
- Purpose: dynamic-link adaptor from TBB’s permit-manager abstraction to the external TCM library.
- Important symbols/config: dynamically resolved function pointers (`tcm_connect`, `tcm_request_permit`, etc.), `TCMLIB_NAME`, `tcm_client` class, `tcm_adaptor_impl` with demand mutex/client id, `renegotiation_callback`, and `tcm_adaptor::{initialize,is_initialized,print_version,create_client,register_client,adjust_demand}`.
- Dependencies/integration/risk: depends on `pm_client`, `permit_manager`, `dynamic_link.h`, `tcm.h`, and arena concurrency APIs. Integration role is concurrency negotiation: TBB asks TCM for permits, updates arena concurrency from permit data, and registers/unregisters worker threads with TCM. Risks include dynamic-link optionality, permit staleness handling, and lock ordering around `my_demand_mutex` plus per-client permit mutex.
