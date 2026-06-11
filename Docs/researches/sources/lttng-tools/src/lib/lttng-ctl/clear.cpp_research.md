# Research: sources/lttng-tools/src/lib/lttng-ctl/clear.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/clear.cpp`
- Purpose: async handle for “clear session” completion against sessiond.
- Key symbols: `lttng_clear_handle` stores socket, poll set, receive buffer, state machine, and optional result code; `handle_state_transition()` currently accepts only an `lttcomm_lttng_msg` with no command header/data; `lttng_clear_handle_wait_for_completion()` polls until `END`, timeout, or error; `lttng_clear_session()` sends `LTTCOMM_SESSIOND_COMMAND_CLEAR_SESSION` and returns a live handle.
- Dependencies/integration: uses `connect_sessiond()`, `lttcomm_send_creds_unix_sock()`, `lttcomm_recv_unix_sock()`, `lttng_poll_*`, `lttng_dynamic_buffer`, and `lttcomm_session_msg/lttcomm_lttng_msg`.
- Risks/study notes: state enum has unused `COMMUNICATION_STATE_RECEIVE_COMMAND_HEADER`, suggesting shared pattern with richer async handles; success path rejects any nonzero `cmd_header_size`/`data_size`, so protocol expansion would require client changes.
