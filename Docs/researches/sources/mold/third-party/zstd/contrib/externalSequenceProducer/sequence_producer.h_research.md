# Research: sources/mold/third-party/zstd/contrib/externalSequenceProducer/sequence_producer.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/externalSequenceProducer/sequence_producer.h`
- **Purpose / symbols:** Declares `simpleSequenceProducer()` and includes `zstd.h` with `ZSTD_STATIC_LINKING_ONLY` enabled.
- **Integration / risks / notes:** Thin ABI bridge between the demo main program and the producer implementation. Header guard name `MATCHFINDER_H` is generic and not obviously project-scoped.
