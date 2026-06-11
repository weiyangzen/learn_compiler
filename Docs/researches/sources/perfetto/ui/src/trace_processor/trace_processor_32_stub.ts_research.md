# Research: sources/perfetto/ui/src/trace_processor/trace_processor_32_stub.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/trace_processor_32_stub.ts`
- Purpose: Throwing fallback module used when 32-bit trace processor wasm is unavailable under memory64-only builds.
- Important symbols/config: Default export is an IIFE typed as `never` that throws a targeted configuration error.
- Dependencies/integration/risk: Integration guard for Vite aliasing/build modes; runtime failure here indicates build/environment mismatch, not ordinary app logic failure.
