# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-registry.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-registry.cpp`
Purpose: implements a minimal global registry mapping `cl::SubCommand*` to executable handlers.

Important symbols/configuration:
- `getCommands()` returns a static `std::unordered_map<cl::SubCommand*, HandlerType>`.
- `CommandRegistration` inserts a handler at static initialization time.
- `dispatch` returns the registered handler for a subcommand.

Dependencies/integration:
- Core glue for all XRay subcommands in this subset.
- Uses `std::function<Error()>` as the uniform command signature.

Risks:
- Global static initialization ordering matters across translation units, though the local-static map avoids most construction-order issues.
- Assertions enforce uniqueness and presence; release builds would not guard the same misuse.

Study notes:
- This file is intentionally small but central: every XRay tool file ends by creating a `CommandRegistration`.
