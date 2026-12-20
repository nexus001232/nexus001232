# Keane Justin Kijanto

Undergraduate student in Artificial Intelligence Technology at I-Shou University, Taiwan.
I build support, integration, and workflow software — and turn intermittent bugs into tests another engineer can run.

## Pinned projects

- **[jarvis-os-community](https://github.com/nexus001232/jarvis-os-community)** (`MIT`) — Next.js 16 and Python 3.14 loopback control center for tasks, reminders, jobs, and daily briefings. Closes the editor on ambiguous saves (`5xx`/network abort) to prevent blind retries, broadcasts sign-out across tabs, and binds demo warnings to `/api/session`. Verified with 54 backend tests, 5 frontend unit tests, lint/typecheck/build, and 12 Chrome Playwright scenarios (including axe-core checks).
- **[helpdesk-ticketing-system](https://github.com/nexus001232/helpdesk-ticketing-system)** (`MIT`) — Flask and SQLite service-desk demo with fail-closed operator authentication, CSRF validation, linear status transitions, 4h/24h/72h elapsed-hour overdue triage, version-checked optimistic concurrency (`409` on stale edits), and CSV formula neutralization. Verified with 17 pytest tests and Chrome lifecycle checks through read-only closure.
- **[engineering-portfolio](https://github.com/nexus001232/engineering-portfolio)** — Case studies, screenshots, and workflow recordings for [JARVIS Control Center](https://github.com/nexus001232/engineering-portfolio/tree/main/jarvis-control-center) and [Enquiry Recovery](https://github.com/nexus001232/engineering-portfolio/tree/main/enquiry-recovery) (JavaScript, IndexedDB, BroadcastChannel). Enquiry Recovery fixes a cross-tab lost-update race by committing validation and writes inside one IndexedDB transaction, retaining 20/20 competing enquiries across 10 tab pairs in Chrome.

## Engineering principles

- Reproduce the failure first; keep the fix minimal and test the exact regression.
- Separate deterministic state transitions from external side effects and document what happens on uncertainty.
- Keep public repositories synthetic: fictional data, loopback defaults, no credentials or private records.

## Focus & background

- **Stack:** Python 3.14, Flask, SQL / SQLite / PostgreSQL (RLS schema reference), TypeScript, Next.js 16, React 19, JavaScript, Playwright, pytest.
- **Experience:** 6-month IT internship at Sheraton & Four Points, Surabaya (2024) — network security, access control, databases, and server management.
- **Open to:** IT / Technical Support, Junior Software / Integration Engineering, and AI / Automation opportunities compatible with undergraduate studies in Taiwan.
- **Contact:** keanejustin10@gmail.com
