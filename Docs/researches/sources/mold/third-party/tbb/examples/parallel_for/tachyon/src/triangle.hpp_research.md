# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/triangle.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/triangle.hpp`
- Purpose: Public triangle factory declarations plus private structure/method declarations when `TRIANGLE_PRIVATE` is set.
- Key symbols: `newtri`, `newstri`, `tri`, `stri`, and static helpers under the private block.
- Dependencies/integration: Serves both as API and implementation-detail header depending on compile-time macro.
- Risks/study notes: Mixed public/private use via macro is old-school and fragile, but it keeps the object layout co-located with the factory API.
