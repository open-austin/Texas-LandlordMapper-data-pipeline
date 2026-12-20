# Cross-Repo GitHub Project Lifecycle

This document adapts the `setup-project-workflows` Team Kanban profile for cross-repository tracking across the three active Texas LandlordMapper repositories (`Texas-LandlordMapper-data-pipeline`, `Texas-LandlordMapper-app`, and `Texas-LandlordMapper-design`; historical `Texas-LandlordMapper-backend` extraction retired per the 2026-12-20 static SQLite MVP decision). Installing this document and `.github/` templates enables live [Project #12](https://github.com/orgs/open-austin/projects/12) automation once tokens/IDs are configured.

Issues own shared discussion, tracking, and acceptance criteria and serve as the shared board cards across repositories; PRs are discrete review and integration points. Several PRs across repositories (for example, a data-pipeline snapshot export change and a paired static app schema update) may reference the same tracking issue using descriptive references (`Refs <owner>/<repo>#<number>`) so partial merges leave unfinished acceptance open.

| Stage | Starting meaning |
| --- | --- |
| Backlog | Captured work awaiting prioritization. |
| Upcoming | Selected for the next sprint or sync cycle. |
| On Deck | Ready to start with clear scope and dependencies. |
| Active | Work in progress. |
| Blocked | Waiting on an identified dependency or decision. |
| Done | Shared outcome meets acceptance criteria. |

## Setup record (pending provisioning)

- **Scope:** Open Austin organization project (#12) tracking `Texas-LandlordMapper-data-pipeline`, `Texas-LandlordMapper-app`, and `Texas-LandlordMapper-design`.
- **Status:** Templates installed locally; `PW_AUTOMATION_ENABLED` and `PW_NATIVE_SETTINGS_VERIFIED` are unset/disabled until the board IDs, status field/option IDs, and GitHub App or project token are configured and native workflows are manually verified.
