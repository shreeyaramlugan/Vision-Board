# Virtual Vision Board

> **Visualise. Plan. Act. Become.**

Virtual Vision Board is a visual goal-setting and adaptive daily-planning platform for individuals and entrepreneurs. It connects the things users want to achieve with goals, milestones, tasks, habits, daily plans and measurable progress.

Its central promise is:

**Turn your vision into a plan, your plan into daily action, and your daily action into measurable progress.**

## Project status

The project is in its **Technical Feasibility & Proof-of-Concept** phase.

The approved feasibility baseline is **VVB-TF-001 v1.0**:
- 6 sprints
- 45 work packages
- 176 planned hours
- 18 hours of contingency
- 194-hour maximum planning envelope
- 30-hour weekly capacity

The feasibility programme evaluates the approved architecture and validates the critical technical foundations before full product implementation. A planned feature or technology is not considered implemented merely because it appears in this README or in the architecture documentation.

## Product direction

The intended user journey is:

1. Create an account and workspace.
2. Build a visual vision board using images and text.
3. Connect vision-board elements to goals.
4. Break goals into measurable milestones.
5. Organise milestones into tasks and subtasks.
6. Complete a daily check-in and indicate available time.
7. Work from an adaptive daily plan.
8. Track habits and task completion.
9. Receive in-app reminders.
10. Reflect on the day and review progress.

The product is designed to balance visual inspiration with practical execution. Every vision should have a pathway, and every day should offer an opportunity to move forward.

## MVP scope

The planned MVP includes:

- User accounts and workspace management
- Vision Studio and vision-board editing
- Goals and milestones
- Tasks and subtasks
- Daily check-ins and reflections
- Habit tracking
- Deterministic adaptive planning
- In-app notifications
- Progress analytics and weekly reviews
- Responsive, installable Progressive Web App (PWA)
- Selected offline workflows

The MVP is intended to work without an external AI service. Local-first AI assistance is an architectural extension, not a dependency for core product functionality.

### Initial exclusions

The initial MVP does not include social networking, public board sharing, team collaboration, payment processing, native mobile applications, external AI APIs by default, email or push notifications, advanced calendar synchronisation, or a complex automation builder.

## Approved architecture baseline

The following decisions have been approved and form the current architecture baseline:

| Area | Approved direction |
|---|---|
| Primary language | C# |
| Web framework | ASP.NET Core |
| Frontend | Blazor Web App |
| Client execution | Interactive WebAssembly |
| UI component foundation | MudBlazor |
| Database | PostgreSQL |
| Data access | Entity Framework Core with Npgsql |
| Application architecture | ASP.NET Core modular monolith |
| Authentication | ASP.NET Core Identity |
| Offline support | PWA and IndexedDB |
| Image storage | Provider-neutral object storage |
| Planning engine | Deterministic C# engine |
| AI integration | Local-first adapter |

The detailed decisions are recorded in ADR-001 through ADR-012. Any change to an approved architecture decision must follow the project's architecture decision/change-control process.

## Planned solution structure

The intended solution is organised around clear dependency boundaries:

```text
virtual-vision-board/
├── src/
│   ├── VirtualVisionBoard.Web/
│   ├── VirtualVisionBoard.Client/
│   ├── VirtualVisionBoard.Application/
│   ├── VirtualVisionBoard.Domain/
│   ├── VirtualVisionBoard.Infrastructure/
│   └── VirtualVisionBoard.Contracts/
├── tests/
│   ├── UnitTests/
│   ├── IntegrationTests/
│   ├── ComponentTests/
│   └── EndToEndTests/
├── docs/
│   ├── architecture/
│   ├── ADR/
│   └── technical-feasibility/
├── .gitignore
├── README.md
└── VirtualVisionBoard.sln
```

This is the planned repository layout. Projects and folders will be introduced as their corresponding work packages are executed; empty or future-state folders should not be mistaken for completed implementation.

### Dependency principles

- The Domain layer must not depend on Infrastructure, Web or Client.
- The Client must not reference database or server implementation projects.
- Server-side business rules, secrets and privileged operations must remain server-side.
- The Web host owns the API and hosts the client assets.
- PostgreSQL is the authoritative persistent data store.
- IndexedDB is a local cache/offline working store, not the authoritative database.
- Image binaries belong in object storage; the database stores their metadata and storage references.

## Repository conventions

- Default branch: `main`
- Feature branches: `feature/<short-description>`
- Bug-fix branches: `fix/<short-description>`
- Documentation branches: `docs/<short-description>`
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.

Examples:

```text
feat: add vision board workspace model
fix: prevent cross-workspace task access
docs: record offline storage evaluation
test: cover goal milestone progress rules
chore: configure solution build
```

Keep commits focused and avoid committing generated files, local configuration, credentials, personal data or uploaded user content.

## Security and configuration

- Never commit passwords, API keys, access tokens, certificates, connection strings containing credentials, or production secrets.
- Use environment variables, local user secrets or an approved secret manager for sensitive configuration.
- Keep local development settings out of version control.
- Validate and authorise all sensitive operations on the server; client-side checks are not security boundaries.
- Enforce workspace ownership and access rules on every relevant server request.
- Do not place real user uploads, personal records or production data in the repository.

## Development status and documentation

The `docs/` directory is the source of truth for project requirements, architecture, technical decisions, feasibility evidence and delivery governance.

During the feasibility phase, consult:
- `docs/ADR/` for approved architecture decisions.
- `docs/technical-feasibility/` for the approved feasibility plan, sprint baseline, work-package register, acceptance criteria, dependencies, risks and evidence.
- The sprint review records for verified outcomes and outstanding conditions.

Only record a technical capability as validated after the corresponding acceptance criteria have been tested and evidence retained.

## Quality goals

The project aims for:

- Clear separation of domain, application, infrastructure and presentation concerns
- Server-enforced authentication and workspace authorisation
- Reliable persistence and data integrity
- Responsive and accessible user experiences
- Explicit offline behaviour and safe synchronisation
- Automated unit, integration, component and end-to-end testing
- Documented technical risks, limitations and architecture decisions

## License

No open-source licence has been selected yet. Until a licence is added to this repository, do not assume that the source is available for reuse, redistribution or modification under an open-source licence.
