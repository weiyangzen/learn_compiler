# Research: sources/lttng-tools/src/common/fd-tracker/inode.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-tracker/inode.cpp`
Implements inode identity tracking and delayed-unlink support used by the fd tracker. Core symbols are `lttng_inode_registry_create/get_inode/destroy`, `lttng_inode_rename`, `lttng_inode_unlink`, `lttng_inode_put`, the internal `lttng_unlinked_file_pool`, and the refcounted/RCU-managed `lttng_inode` object keyed by `(device, inode)`. Dependencies include directory-handle operations, URCU hash tables and refs, filesystem syscalls, optional values, recursive mkdir/rmdir utilities, and hashing helpers. Integration role: this file lets suspendable handles survive logical unlink by renaming files into a managed pool until the last reference drops, and it deduplicates inode objects when multiple handles reference the same file. Risks/study notes: correctness depends on tracker-side locking around pool access, unlink is implemented as rename-into-pool not immediate deletion, and path/directory-handle ownership transfers are subtle but central.
