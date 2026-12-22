# Client Delay Rescheduling

**Purpose** — Estimate the impact of a late client handoff using actual calendar availability and the remaining workload.

~~~text
Manual start → Validate settings → Request Google Calendar free/busy data
  → Merge blocked intervals and buffers
  → Allocate work across available sessions
  → Compare the earliest finish with the promised delivery date
  → Return a recommendation and, when needed, a client message draft
~~~

**Tools** — n8n, JavaScript and the Google Calendar FreeBusy API.

**Human review** — Verify the work estimate, reserve time separately and approve any revised client commitment.
