# Research: sources/perfetto/src/base/vm_sockets.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/vm_sockets.h`
- Purpose: portability shim for VM socket (`AF_VSOCK`) definitions on Linux/Android-family builds.
- Important symbols/config: prefers QNX `<vm_sockets.h>`, then system `<linux/vm_sockets.h>`, else defines fallback `AF_VSOCK` and `sockaddr_vm`.
- Dependencies/integration: used by socket code that wants vsock support without assuming kernel headers are present.
- Risks/study notes: fallback struct layout must match UAPI expectations; only compiled on Linux/Android gated builds.
