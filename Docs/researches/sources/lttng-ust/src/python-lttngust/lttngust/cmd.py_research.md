# Research: sources/lttng-ust/src/python-lttngust/lttngust/cmd.py

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/python-lttngust/lttngust/cmd.py`
Purpose: binary protocol codec for agent/server commands and replies. Important symbols: `_server_cmd_header_struct`, `_ServerCmd*` classes, `_ClientCmdReply*`, `_ClientRegisterCmd`, `_SERVER_CMD_ID_TO_SERVER_CMD`; deps: `struct`, `lttngust.debug`. Integration role: defines the wire format used by `agent.py` to decode server commands (`list`, `enable`, `disable`, `registration done`) and send replies/register messages; risk/study note: parsing is minimal and trusts sizes from the peer, so the exact big-endian layouts are the main ABI surface.
