# Research: sources/perfetto/src/trace_processor/importers/common/machine_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/machine_tracker.cc`
Implements row updates into `MachineTable` for system identity and hardware metadata. `MachineTracker` inserts the machine row in its constructor, then mutates it through setters like `SetMachineInfo`, `SetNumCpus`, and `SetSystemRamBytes`; RAM is additionally normalized via `BytesToGB` using decimal GB and `std::round`. Integration role is central machine-scoped metadata backing many other trackers via `context_->machine_id()`. Risk: GB conversion is intentionally coarse and decimal-based, so it is presentation-oriented rather than exact hardware capacity.
