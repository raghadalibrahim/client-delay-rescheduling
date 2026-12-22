# Client Delay Rescheduling

When client materials arrive late, can the team still meet the original deadline? This manual n8n workflow checks Google Calendar availability, fits the remaining work into open sessions and proposes a new delivery date only when needed.

## Workflow screenshot

![Client Delay Rescheduling Workflow](1.png)

> **Note:** The screenshot shows the original Arabic workflow. The downloadable workflow uses English node names, instructions, results and client drafts.

## Example

A designer needs four hours to finish a landing page. The materials will be ready on Monday, June 15, 2026, the original delivery date. A meeting blocks 11:00 to 15:00. With a 15-minute buffer on either side and a 09:00 to 17:00 shift, the schedule is:

| Local date | Available session used | Work |
| --- | --- | ---: |
| Monday, June 15 | 09:00–10:45 | 105 minutes |
| Monday, June 15 | 15:15–17:00 | 105 minutes |
| Tuesday, June 16 | 09:00–09:30 | 30 minutes |

Assuming the check runs before Monday's shift and Tuesday morning is free, the workflow proposes June 16 and returns a draft for the client. A reviewer decides whether to reserve the time or send the message.

## Setup

1. Import [workflow.json](workflow.json) into n8n. The workflow starts manually.
2. In **Check Google Calendar Availability**, select a Google Calendar OAuth2 credential with free/busy access to each calendar you plan to check.
3. Edit the config object in **Project Settings**. Both date fields are blank in the template. Set them before running.
4. Include calendars for work, leave and other commitments. Mark unavailable periods as **Busy**. Events marked free do not block sessions.
5. Execute the workflow and open the output of **Propose Delivery Date**. Review the dates, sessions and any draft before making commitments.

## Settings

| Field | Default or example | Meaning |
| --- | --- | --- |
| project | Landing page | Name used in the client draft |
| materialsAvailableOn | YYYY-MM-DD | Confirmed date when all required inputs are available |
| promisedDeliveryOn | YYYY-MM-DD | Original deadline, compared by local date |
| remainingMinutes | 240 | Estimated work left, from 1 to 24,000 minutes |
| calendarIds | ['primary'] | One to ten distinct calendars |
| timeZone | Asia/Riyadh | Time zone for work hours and delivery dates |
| workDays | [7, 1, 2, 3, 4] | Sunday through Thursday. Monday is 1 and Sunday is 7. |
| workStart / workEnd | 09:00 / 17:00 | One same-day shift per working day |
| bufferMinutes | 15 | Time reserved before and after each busy interval |
| minSessionMinutes | 30 | Minimum useful opening. A shorter final remainder can fit in a smaller gap. |
| searchDays | 30 | Calendar days to examine, from 1 to 90 |

The search starts on the later of today and the materials date. It skips past time and merges overlapping busy intervals. A future materials date assumes availability at the start of the shift. For a mid-day handoff, run the check after receipt or block the earlier hours.

## Reading the result

| State | Action |
| --- | --- |
| keep_original | The work fits. Keep the agreed date even if the earliest finish is sooner. |
| reschedule_proposed | Review the new date and draft. Check availability again before confirming. |
| no_capacity | Review the unscheduled minutes and extend the search window or revise the workload. |
| calendar_error | Verify access and the time range returned by every calendar. |
| work_hours_review | Adjust shift boundaries affected by a time zone change. |

Session start and end values are UTC timestamps. The local field shows the configured time zone's clock times. The workflow reads availability without creating events or sending messages.

## Verification

Local tests use simulated calendar responses. Verify the OAuth connection and time zone with a test calendar after import.

[Project summary](PROJECT_SUMMARY.md) · [Security policy](SECURITY.md) · [MIT license](LICENSE)
