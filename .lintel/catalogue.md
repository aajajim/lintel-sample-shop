# Profile catalogue

Every profile this installation can see. Installed ones are marked.
To add one: record the decision, then run the installer with `--add <id>`.

## Stack

| Profile | Installed | What it is | Use when |
|---|---|---|---|
| `auth/oidc` |  | Sign-in delegated to an OpenID Connect identity provider | Users already have accounts in an organisational or third-party identity provider. |
| `backend/python-fastapi` | yes | Python service with FastAPI, layered around a pure domain package | Business logic or calculation engines in Python, exposed through an HTTP API. |
| `database/oracle` |  | Oracle Database with versioned migrations and a dedicated CI job | The organisation requires Oracle. |
| `database/postgresql` | yes | PostgreSQL with versioned, reversible migrations | The default for any shared, multi-user system. |
| `database/sqlite` |  | SQLite file database with versioned migrations | A prototype, a single-user tool, or an embedded store. Not for several concurrent writers. |
| `frontend/angular` |  | Angular with strict TypeScript, standalone components and signals | A web front end in an organisation that standardises on Angular, or a form-heavy application that benefits from its built-in structure. |
| `frontend/react-ts` |  | React with TypeScript in strict mode, built with Vite | A web front end where the team knows React or wants the largest component ecosystem. |
| `reporting/power-bi` |  | Power BI reporting on a dedicated, versioned reporting layer | Dashboards and reports are built in Power BI by people other than the application's developers. |
| `storage/s3` |  | S3-compatible object storage behind one adapter | Files uploaded, generated or exchanged by the application. |

## Rigor

| Profile | Installed | What it is | Use when |
|---|---|---|---|
| `rigor/regulated` |  | Enterprise and regulated contexts: strict typing, mandatory in-code documentation, blocking CI, enforced architecture, recorded human approvals, audit trail | The system handles sensitive or regulated data, is subject to audit, or the organisation requires traceable approvals. |
| `rigor/standard` | yes | Default quality base: one check command, tests first, independent review, human merge approval | Any project without a formal regulatory or audit requirement. |

## Delivery

| Profile | Installed | What it is | Use when |
|---|---|---|---|
| `delivery/continuous` | yes | Each change is released on its own, as soon as it is reviewed | A small or young project where every merged change can go to production by itself. |
| `delivery/staged-release` |  | Three environments (DEV, UAT, PROD): changes are grouped into a release, tested by users in UAT, signed off, then promoted | Production must keep running untouched while new work is developed, and users must test and accept a release before it goes live. |

## Data patterns

| Profile | Installed | What it is | Use when |
|---|---|---|---|
| `pattern/append-only` |  | Tables where rows are only ever inserted | A record must be provably unaltered: ledgers, audit logs, signed events. |
| `pattern/bitemporal` |  | Keep both when a fact was true and when the system knew it | Users must reproduce what the system showed at a past date, or correct past data without losing what was previously recorded. |
| `pattern/dynamic-fields` |  | User-defined fields driven by a catalogue instead of schema changes | Administrators must add or change fields on an entity without a release, and those fields must still be validated and reportable. |
| `pattern/outbox` |  | Publish messages to other systems reliably by writing them in the same transaction as the data | A change in the database must reliably trigger a message or a call to another system, with no loss and no phantom. |
| `pattern/row-level-security` |  | Isolate tenants or owners in the database itself | Several tenants, entities or workspaces share tables and must never see each other's rows. |
