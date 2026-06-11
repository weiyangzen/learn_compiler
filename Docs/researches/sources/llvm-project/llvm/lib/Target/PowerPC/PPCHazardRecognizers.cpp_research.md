# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCHazardRecognizers.cpp

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCHazardRecognizers.cpp`
- Purpose: implements two PowerPC scheduler hazard recognizers: a scoreboard-based dispatch-group recognizer for OoO cores and a dedicated PowerPC 970 finite-state recognizer.
- Important symbols:
  - `PPCDispatchGroupSBHazardRecognizer`:
    - Tracks `CurGroup`, `CurSlots`, `CurBranches`.
    - `isLoadAfterStore` detects load-after-store or branch-after-CTR-set hazards within the current dispatch group.
    - `mustComeFirst` classifies schedule classes that must occupy the first slot and determines slot width.
    - `PreEmitNoops`/`EmitNoop` insert or account for group-terminating noops, keyed partly by CPU directive (`DIR_PWR6/7/8/9`).
  - `PPCHazardRecognizer970`:
    - Uses `GetInstrType` from PPC970 TSFlags to classify issue-unit/dispatch properties (`isFirst`, `isSingle`, `isCracked`, load/store).
    - Tracks `HasCTRSet`, up to four prior stores (`StoreValue/Offset/Size`), and `NumIssued`.
    - `isLoadOfStoredAddress` detects exact/overlapping same-base address hazards inside a dispatch group.
- Dependencies:
  - Tied to scheduler data (`ScheduleDAG`, `SUnit`, itinerary/sched class info), PPC TSFlags, and subtarget CPU directives.
  - Uses external `PPC::getNonRecordFormOpcode` to special-case record-form instructions in grouping.
- Integration role:
  - Guides pre-RA scheduling/noop insertion to avoid dispatch-group structural hazards that would cause replay/flush penalties on specific PPC microarchitectures.
- Risks:
  - The file itself notes P7-specific assumptions and missing cases like microcoded/serialized operations.
  - Hazard logic is partly duplicated from itinerary knowledge instead of being derived entirely from machine models.
- Study notes:
  - The two recognizers are conceptually different:
    - one extends scoreboard scheduling with dispatch-group rules,
    - the other is a hand-built PPC970 issue automaton.
  - For performance work, `mustComeFirst`, branch-count limits, and store/load same-group checks are the highest-signal areas.
