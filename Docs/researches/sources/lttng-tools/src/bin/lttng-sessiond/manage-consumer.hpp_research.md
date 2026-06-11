# Research: sources/lttng-tools/src/bin/lttng-sessiond/manage-consumer.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/manage-consumer.hpp`
- Purpose: declares the consumer-management thread launcher.
- Important symbols: `launch_consumer_management_thread(struct consumer_data *)`.
- Dependencies/configuration: includes `lttng-sessiond.hpp`.
- Integration role: small API used by consumer startup code.
- Risks/study notes: none beyond the raw `consumer_data*` lifetime contract implied by the signature.
