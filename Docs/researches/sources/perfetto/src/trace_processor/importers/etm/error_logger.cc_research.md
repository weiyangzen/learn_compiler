# Research: sources/perfetto/src/trace_processor/importers/etm/error_logger.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/error_logger.cc`
Purpose: OpenCSD error-log adapter that records last global/per-channel errors and converts library return codes into `base::Status`. `ToErrorOrKeepGoing` is the key policy function mapping OpenCSD responses to either status failure or a “keep decoding?” bool.
Integration: shared by frame and packet decoders to normalize third-party error handling. Risks/study notes: messages below `OCSD_ERR_SEV_ERROR` are ignored; `setOutputLogger` hard-fails, so external log redirection is intentionally unsupported.
