# Samsad

**Politics with version history.**

Samsad is a civic accountability and transparency platform concept for Nepal. It is designed to make political promises and public development projects easier to find, follow, discuss, and verify. Rather than letting commitments disappear after an election or remain scattered across speeches and reports, Samsad gives each commitment a public record that can develop over time.

> **Project status:** Samsad is currently a frontend prototype. It demonstrates key public pages and parts of the citizen–politician accountability experience using sample data and browser-local storage. It is not yet a production civic-record service: it has no production backend, database, authoritative identity verification, or managed evidence storage. Features described as planned below are product direction, not claims about what is live today.

## Concept note

### The problem

Citizens may have difficulty answering basic questions about public commitments and local development:

- What did a representative promise?
- Which projects are connected to those promises?
- What progress has been reported, and when?
- Does the reported progress match what residents see?
- Where can a resident raise a concern, and has anyone responded?
- How can people assess a representative beyond campaign messaging?

Promises, project updates, public documents, and residents’ observations can be dispersed across different channels. That makes it hard to preserve context, compare reported and observed progress, or return to an issue later. A lack of practical civic information can also make it harder for people to know which institution is responsible or how to participate.

Samsad is intended to address these gaps by making public commitments legible as records with timelines, evidence, and community feedback. The platform is a civic-information and participation concept—not a replacement for official government records, public authorities, journalism, or formal complaint channels.

### The proposed solution

Samsad connects political promises to structured development projects and gives the public a clear way to follow their status. Politicians can publish commitments and progress; residents can review projects, contribute observations, and raise local concerns; the resulting history is intended to help the public understand both delivery and delay.

The central product idea is:

1. **Promises become entries.** A commitment is recorded in a form that can be tracked rather than treated as a one-time announcement.
2. **Projects become timelines.** Progress updates, milestones, expected dates, and supporting evidence build a history.
3. **Citizens become verifiers.** Residents can compare public updates with local observations and contribute feedback.
4. **Accountability becomes inspectable.** Public profiles and project records bring delivery, delays, disclosures, and engagement together.
5. **Civic knowledge supports participation.** Practical learning material helps users understand governance, rights, and institutions.

### Intended outcomes

Samsad aims to:

- Make it easier for people to find promises and projects relevant to their area.
- Preserve a chronological, understandable record of reported project progress.
- Give residents a meaningful way to add observations and ask questions.
- Encourage representatives to publish updates and respond to community feedback.
- Make transparency information and performance indicators easier to inspect.
- Improve civic literacy with concise, practical educational content.

These are intended outcomes, not measured impact claims. Demonstrating the product loop with users and reliable data is necessary before making claims about real-world accountability or civic outcomes.

## People and roles

### Citizens and residents

The intended citizen experience is to:

- Browse public representatives and development projects.
- Explore public information across regions.
- Focus on projects and representatives relevant to their own ward or constituency.
- Verify a project’s reported status and add context.
- Comment on project updates and, in the planned workflow, report local issues.
- Follow their own activity and receive relevant in-app updates.
- Learn about local governance, elections, rights, and public processes.

The product direction is to let people **view public information broadly** while limiting participation actions to the user’s own area. That boundary must ultimately be enforced by trusted server-side identity and authorization; a client-only prototype cannot guarantee it.

### Politicians and public representatives

The intended representative experience is to:

- Publish manifesto commitments and connect them to projects.
- Create projects with a location, timeline, milestones, and status.
- Share progress updates and supporting material.
- Respond to citizen issues and project discussion.
- Publish voluntary transparency documents, such as campaign expense reports, asset declarations, funding sources, or policy reports.
- Review public performance information and community feedback.

### Public observers

People who are not signed in should be able to explore public profiles, projects, regions, and civic education content. Public data should remain understandable without requiring participation or an account.

## Product areas and features

The following status distinguishes prototype behavior from the intended product. A visible screen or sample metric is not, by itself, proof that a feature is connected to authoritative data or production services.

| Product area | Purpose | Current prototype | Intended direction |
|---|---|---|---|
| **Homepage** | Explain the platform and help users find its main areas. | Landing page with feature, statistics, and call-to-action sections. | Guide residents into locally relevant records and participation. |
| **Explore** | Browse representatives, projects, and transparency indicators. | Tabs for politicians, projects, and transparency leaders, populated by sample data. | Search and compare verified, sourced public records. |
| **Project records** | Show what a project is, where it is, who is associated with it, and how it is progressing. | Project detail pages show status, progress, milestones, updates, sample evidence, comments, and verification controls. | Maintain an auditable, sourced timeline linking promises, delivery, evidence, and public updates. |
| **Community verification** | Let residents share observed project status. | A signed-in prototype user can submit or update a local status vote with a note and selected filenames. | Aggregate eligible community observations with evidence and transparent confidence rules. |
| **Project discussion** | Give residents and representatives a place to discuss a project. | Comments can be stored in the browser; selected file names are not uploaded as evidence. | Provide accessible, moderated discussion with durable records and representative replies. |
| **Regional explorer** | Help people navigate from province to district, municipality, and ward. | Cascading selectors filter sample project and representative records. | Use a maintained regional hierarchy and reliable locality mapping. |
| **Representative profiles** | Bring public commitments, projects, and performance context together. | Profile pages show sample manifesto text, badges, scores, and related projects. | Publish source-linked, explainable records with corrections and historical context. |
| **Role-aware dashboards** | Give citizens and politicians workflows relevant to their role. | Citizen and politician dashboard views share an account hub; some activity, project, issue-response, and transparency interactions are local/demo behavior. | Complete and secure the end-to-end citizen–politician accountability cycle. |
| **Issue reporting and response** | Let citizens raise local concerns and representatives respond. | Local issue/response data structures and dashboard response UI exist, but the citizen issue-creation flow is not yet a complete exposed workflow. | Add a validated report form, issue detail/history, evidence handling, and response flow. |
| **Transparency** | Make voluntary disclosures easier to discover. | Dashboard UI can add document titles locally; this does not upload or verify documents. | Store, label, source, and review disclosures with clear publication status. |
| **Civic education** | Help people understand governance and participation. | Education hub and topic pages use sample learning content. | Expand reviewed, accessible material tied to real civic tasks. |
| **Activity and notifications** | Show users what has happened in their participation history. | Activity and in-app notification records are stored in browser-local state. | Provide reliable, privacy-aware history and notifications across devices. |
| **Accountability indicators** | Summarize performance-related information. | Sample scores and counts appear in prototype cards and profiles. | Publish transparent formulas, data sources, limitations, and correction mechanisms before using scores as public assessments. |

### The core accountability loop

The intended first complete product cycle is:

1. A representative publishes or updates a project connected to a public commitment.
2. Residents in the relevant area can find the project and inspect its history.
3. A resident verifies the observed status, comments, or reports an issue.
4. The representative responds or publishes a follow-up.
5. Both sides can see the recorded activity and supporting context.

The project’s Phase 1 plan prioritizes proving this loop before adding more advanced features. See [the Phase 1 feature map](./docs/phase-1-feature-map.md) and [MVP prioritization](./docs/mvp-feature-prioritization.md).

## Trust, safety, and data principles

Public accountability requires trustworthy records and careful handling of identity and evidence. The intended product should follow these principles:

- **Show provenance.** Make clear who supplied a claim, when it was supplied, and what source supports it.
- **Separate reports from facts.** Distinguish an official update, a representative’s statement, and a resident’s observation.
- **Explain indicators.** Publish score inputs, methodology, uncertainty, and known gaps; avoid presenting a prototype score as an authoritative judgment.
- **Preserve history.** Corrections and status changes should be traceable rather than silently erasing prior context.
- **Protect personal information.** Collect only necessary identity data, explain its use, and never expose sensitive identifiers in public records.
- **Make participation boundaries explicit.** Ward-level contribution rules need robust server-side authorization and should not rely on UI hiding.
- **Handle evidence responsibly.** Validate file types and sizes, control access, protect against abuse, and provide moderation and takedown processes.
- **Support review and correction.** People and institutions need a way to challenge inaccurate records and receive a transparent response.

### Current prototype limitations

- Authentication is client-side demonstration logic. It does not validate national or citizenship IDs against an official registry and is not suitable for real identity claims.
- The prototype has no production API, database, durable multi-user synchronization, or server-side authorization.
- Main project and representative records are mock/sample data. Scores, counts, profiles, and evidence examples are illustrative, not verified public facts.
- Participation data is kept in the current browser’s `localStorage`; it is not a shared or backed-up public record.
- Several upload controls retain only file names or browser-local previews. They are not a secure evidence-upload service.
- Issue reporting, politician-created projects, transparency records, and notifications are not yet a complete durable end-to-end workflow.
- Moderation, appeals, anti-abuse protections, privacy operations, and official data integrations remain future work.

Do not use the prototype to submit real national ID numbers, sensitive personal information, or evidence that must be securely retained.

## Delivery direction

### Phase 1: Demonstrate the loop

The current product plan keeps Phase 1 frontend-only and uses mock data plus local storage. Its aim is to demonstrate:

- Role-aware citizen and politician dashboards.
- Citizen project verification and project discussion.
- Issue reporting and politician response.
- Politician project creation and progress updates.
- Personal activity history.

The phase is successful only when a representative can publish/update a project, a resident can respond to it, and both can see the resulting history. The detailed implementation plan is in [the Phase 1 feature map](./docs/phase-1-feature-map.md).

### Later phases

After validating the core loop with users, the product may add:

- Better evidence galleries and progress documentation.
- Representative responses to issues and questions.
- Personal and public activity feeds.
- Notifications and sharing.
- Cross-region comparisons and broader discovery.
- A production API, trusted identity flow, durable storage, moderation, and audit history.

The production-oriented architecture and sequence are described in [the prototype-to-production roadmap](./docs/prototype-to-production-roadmap.md). These plans are not implemented merely because they are documented.

## Design direction

Samsad should feel like a clear public-information service: calm, accessible, and focused on records rather than political promotion.

- **Blue** represents trust and stability.
- **Green** represents progress and positive outcomes.
- **Amber** indicates delays or caution.
- **Red** signals failure, risk, or blocked outcomes.
- Use clear cards, readable timelines, restrained visual depth, and consistent status labels.
- Keep calls to action and badge edges predominantly square; use color to communicate state rather than as decoration alone.
- Design mobile-first so residents can access local information and participate from a phone.

## Application map

### Main routes

| Route | Purpose |
|---|---|
| `/` | Platform introduction and homepage |
| `/explore` | Browse politicians, projects, and transparency leaders |
| `/regions` | Browse sample regional data by administrative area |
| `/project/[id]` | Project timeline, community feedback, and verification |
| `/politician/[id]` | Public representative profile and related projects |
| `/education` | Civic education topic directory |
| `/education/[topicSlug]` | Individual civic education topic |
| `/dashboard/citizen` | Citizen-oriented account hub |
| `/dashboard/politician` | Politician-oriented account hub |
| `/account` | Account route; authenticated users are routed to their role dashboard |
| `/auth` | Prototype identity form and demonstration sign-in |
| `/about` | About Samsad |

### Code organization

```text
src/
  app/                 Next.js App Router pages, layout, and providers
  components/          Shared UI and feature components
  data/                Prototype sample records
  hooks/queries/       React Query hooks
  lib/api/             Data contracts, query keys, and mock API adapter
  lib/auth/            Prototype client-side session logic
  lib/localParticipation.ts
                       Browser-local participation data
  views/               Route-level page experiences
docs/                  Product context, feature plans, and roadmaps
```

The UI reads mock records through `src/lib/api/civicApi.ts`, which is intended to be the integration seam for a future real API. User-entered participation data is handled separately by `src/lib/localParticipation.ts`.

## Technology

- Next.js App Router
- React 18
- TypeScript
- Tailwind CSS
- TanStack Query
- Zod for data validation
- ESLint

## Run locally

### Prerequisites

- Node.js 20.9 or later
- npm 9 or later

### Install and start

```sh
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server on port 3000 |
| `npm run lint` | Run ESLint |
| `npm run build` | Create the optimized production build |
| `npm run start` | Serve the production build locally; run `npm run build` first |

There is currently no test script configured in `package.json`.

### Verify a production build

```sh
npm run lint
npm run build
npm run start
```

## Further reading

- [Samsad context and product guidelines](./docs/civicledger-context-guidelines.md)
- [MVP feature prioritization](./docs/mvp-feature-prioritization.md)
- [Phase 1 feature map](./docs/phase-1-feature-map.md)
- [Implementation roadmap](./docs/implementation-roadmap.md)
- [Prototype-to-production roadmap](./docs/prototype-to-production-roadmap.md)
