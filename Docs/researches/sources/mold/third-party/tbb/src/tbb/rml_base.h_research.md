# Research: sources/mold/third-party/tbb/src/tbb/rml_base.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/rml_base.h`
- Purpose: stable base ABI for RML (Resource Management Layer) client/server interaction, independent of TBB-specific extensions.
- Important symbols/config: abstract interfaces `versioned_object`, `client`, `server`, `factory`; `job` tag type; `factory::status_type`; `RML_PURE` macro optionally injects a custom pure-virtual handler; platform-specific `library_handle` type and `execution_resource_t` on Windows.
- Dependencies/integration/risk: used as the contract beneath `rml_tbb.h/.cpp` and thread-dispatcher/RML server setup. The interface is intentionally conservative because adding virtuals would break ABI for derived classes. Study note: lifetime requirements are explicit, especially that `client` must outlive `acknowledge_close_connection`.
