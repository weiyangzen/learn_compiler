# Research: sources/mold/third-party/zstd/contrib/externalSequenceProducer/Makefile

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/externalSequenceProducer/Makefile`
- **Purpose / configuration:** Builds the `externalSequenceProducer` demo from `sequence_producer.c`, `main.c`, and `libzstd.a`, with include paths into `lib`, `compress`, and `common`.
- **Integration / risks / notes:** Demonstrates the block-level external sequence producer API and depends on internal compressor headers, so it is more of an advanced sample than a stable API client. Cleanup also wipes the lib subtree via `make -C $(LIBDIR) clean`.
