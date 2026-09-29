# Roadmap

These are directions under consideration after v1.0, not commitments or dates. Released changes are tracked in the [CHANGELOG](https://github.com/JawadulHadi/talnt-flow-ai/blob/main/CHANGELOG.md).

## Foundations

- **Shared database:** replace the `localStorage` adapter with a backend such as Postgres behind a NestJS API, or Supabase, so teams share one pipeline.
- **Sign-in and permissions:** authentication, plus enforcement of the four roles on the Team page.
- **CI:** type check, lint, tests and build on every pull request.

## Recruiting workflow

- **Real email delivery** through a transactional email provider, with the templates editable.
- **Interview scheduling** connected to calendars.
- **Real integrations:** OAuth connections that import applicants from job boards and sync with HRIS systems.
- **Résumé parsing:** extract contact details and skills from uploaded PDFs, with the recruiter confirming the fields.

## Agent

- **Direct database tools** once the backend exists, instead of a browser snapshot.
- **Scheduled runs**, for example a nightly triage that leaves proposals waiting for review in the morning.
- **Run history:** keep past runs and proposals, and record who approved what, for auditability.

Have an idea? [Open a feature request](https://github.com/JawadulHadi/talnt-flow-ai/issues/new/choose).
