# Research: sources/lttng-tools/src/common/sessiond-comm/agent.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/agent.hpp`
Defines the packed wire protocol used to communicate with logging agents. Core symbols are `enum lttcomm_agent_command`, `enum lttcomm_agent_ret_code`, and packed payloads like `lttcomm_agent_hdr`, `lttcomm_agent_enable_event`, `lttcomm_agent_disable_event`, and list replies with flexible-array payloads.
Dependencies are `common/compiler.hpp`, `common/macros.hpp`, and `lttng/lttng.h` for constants like `LTTNG_SYMBOL_NAME_LEN`. Integration role is binary compatibility across processes/languages, so `LTTNG_PACKED` and fixed-size fields matter.
Risks: command/version skew, reliance on external string length constraints, and careful handling of `filter_expression_length` and flexible array payload sizing to avoid parsing bugs.
