# Research: sources/lttng-tools/include/lttng/userspace-probe-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/userspace-probe-internal.hpp`
Internal representation and serialization of userspace probe locations and lookup methods. It defines lookup-method and location comm structs, concrete function and tracepoint payloads, callback-based equality/hash/MI hooks, and real location structs that also retain open binary file descriptors via `fd_handle` to pin the backing inode. Integration role is translating public probe-location builders into stable protocol payloads and safe runtime objects. Main risks are serialization correctness and file-descriptor/lifetime handling around instrumented binaries.
