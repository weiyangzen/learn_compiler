# Research: sources/systemtap/runtime/transport/transport_msgs.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/transport/transport_msgs.h`
- Purpose: wire protocol definition for messages exchanged between the kernel module and userspace (`stapio`/`staprun`).
- Important symbols: command enum beginning at `STP_START = 0x50` to force protocol break at version 5.0; trace framing struct `_stp_trace` with UTF-8 magic; payload structs for start, relocation, timezone, privilege credentials, remote identity, namespace pid, and mount namespace fds.
- Dependencies/config: comments stress backward compatibility, especially for relocation messages.
- Integration role: used by control-channel code and relocation handling to serialize runtime/userland coordination.
- Risks/study notes: existing struct layouts are protocol ABI; field size/order changes are dangerous; `DEBUG_TRANS` command-name table must stay aligned with enum ordering.
