# Research: sources/perfetto/src/trace_processor/importers/etm/error_logger.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/error_logger.h`
Purpose: interface declaration for the OpenCSD error adapter. Exposes OpenCSD callback overrides plus convenience wrappers `ToStatus` and `ToErrorOrKeepGoing`.
Integration: embedded inside `EtmV4Decoder` and `FrameDecoder`. Risks/study notes: header declares a private `ToError(ocsd_datapath_resp_t)` overload that is not defined in the visible `.cc`; current callers do not appear to need it, so it reads as dead/incomplete API surface.
