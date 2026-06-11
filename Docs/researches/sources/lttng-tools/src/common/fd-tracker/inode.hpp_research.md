# Research: sources/lttng-tools/src/common/fd-tracker/inode.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-tracker/inode.hpp`
Declares the inode registry and unlinked-file-pool interfaces used by the fd tracker. Important functions are pool create/destroy, registry create/get/destroy, location borrowing, location directory-handle ref acquisition, rename, unlink, and put. Dependencies are limited to `directory-handle` and `<stdbool.h>`. Integration role: this header exposes the inode abstraction that decouples logical file identity from the lifetime of any one open fd. Study note: the header comment explicitly warns that the unlinked-file pool may consume an extra fd outside tracker accounting.
