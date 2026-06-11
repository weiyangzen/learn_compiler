# Research: sources/llvm-project/llvm/tools/dsymutil/Reproducer.cpp

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/Reproducer.cpp`
- Purpose: implements dsymutil reproducer generation/use through VFS wrapping and file collection.
- Important symbols: `createReproducerDir`, `ReproducerGenerate`, `ReproducerUse`, `Reproducer::createReproducer`, `generate`.
- Dependencies: `FileCollector`, redirecting VFS YAML loader, environment variables, process/path helpers.
- Integration role: lets dsymutil either capture all accessed inputs for bug reproduction or replay from an existing reproducer directory.
- Risks: destructor-triggered generation/cleanup means behavior depends on object lifetime; environment variables override temp-dir selection; failure to build a VFS mapping aborts setup.
- Study notes: generation mode swaps the real FS with a collector-backed VFS; use mode builds a redirecting VFS from `mapping.yaml`.
