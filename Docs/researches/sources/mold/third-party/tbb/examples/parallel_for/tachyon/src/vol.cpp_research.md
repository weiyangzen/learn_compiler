# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/vol.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/vol.cpp`
- Purpose: Implements scalar-volume object creation, ray marching, and raw volume loading.
- Key symbols: `newscalarvol`, `VoxelColor`, `scalar_volume_texture`, `LoadVol`, `scalarvol_bbox`.
- Dependencies/integration: Reuses `box` objects as volume bounds, stores `scalarvol` in `texture.img`, and calls `shade_transmission` for residual transparency.
- Risks/study notes: Volume loading is lazy and mutates shared `vol->loaded/data` without synchronization; ray marching uses nearest-neighbor sampling and many manual slab-intersection steps; `LoadVol` ignores short reads.
