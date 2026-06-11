# Research: sources/mold/third-party/tbb/test/common/tls_limit.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/tls_limit.h`
RAII utility that exhausts most TLS/FLS keys so tests can run under constrained thread-local-storage conditions. `LimitTLSKeysTo` allocates up to `LIMIT` keys, frees back down to `keep_keys`, and releases the remainder in the destructor, with Windows and pthread implementations. Dependencies are OS TLS APIs and `config.h`; primary risk is invasive process-global resource consumption, so it is only suitable for isolated tests.
