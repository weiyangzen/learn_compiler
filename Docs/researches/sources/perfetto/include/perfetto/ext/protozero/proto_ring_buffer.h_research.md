# Research: sources/perfetto/include/perfetto/ext/protozero/proto_ring_buffer.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/protozero/proto_ring_buffer.h`
Implements a byte-stream message framer abstraction: `RingBufferMessageReader` manages append/read cursors over `base::PagedMemory`, and subclasses supply `TryReadMessage`; `ProtoRingBuffer` is the protobuf-specific implementation. Important configuration is `kMaxMsgSize = 64MB`, plus read/write cursor reset/recompact/expand behavior. Main risks are pointer invalidation after `Append`, sticky `failed_` on fatal framing errors, and header parsing being virtual so correctness depends on the derived implementation not shown here.
