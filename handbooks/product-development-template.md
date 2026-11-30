# Product Development Template

Use this standard to initialize and maintain software projects with AI agents. Keep project knowledge in version-controlled Markdown and enforce development rules through executable checks wherever possible.

## Repository structure

```text
repository/
├── README.md
├── AGENTS.md
└── docs/
    ├── PRODUCT.md
    ├── DEVELOPMENT.md
    ├── BACKLOG.md
    └── changelog/
        └── unreleased/
```

| Resource | Purpose |
|---|---|
| `README.md` | Project introduction, setup, and quick start. |
| `AGENTS.md` | Agent responsibilities, operating rules, and workflows. |
| `docs/PRODUCT.md` | Authoritative product specification. |
| `docs/DEVELOPMENT.md` | Architecture, technical implementation, and development practices. |
| `docs/BACKLOG.md` | Proposed and prioritized changes, including those under development. |
| `docs/changelog/unreleased/` | Active change requests and their development records. |
| `docs/changelog/` | Immutable archive of released change requests. |

Use the following templates. Populate them with confirmed project information, omit irrelevant sections, and add source code, tests, and configuration as required. Split documentation into linked component files only when necessary.

## README.md

Provide the information required to understand, install, and run the project. Link to authoritative documentation rather than duplicating it.

```md
# Project Name

## Overview

## Installation and Setup

## Quick Start

## Documentation

- [Agent instructions](AGENTS.md)
- [Product specification](docs/PRODUCT.md)
- [Development documentation](docs/DEVELOPMENT.md)
- [Backlog](docs/BACKLOG.md)
- [Changelog](docs/changelog/)
```

## AGENTS.md

Copy the following instructions into the repository root. Agent roles and workflows are defined here; separate agent skills are not required.

```md
# Agent Instructions

## General Rules

- Follow the role requested by the user. Read the relevant repository documentation and existing change request records before starting work.
- Treat docs/PRODUCT.md as the authoritative product specification and docs/DEVELOPMENT.md as the authoritative technical reference. An approved active change request supersedes the affected product requirements for that change only.
- Work within approved scope. Clarify material ambiguities and obtain user approval for material scope or architectural changes.
- Prefer executable scripts, tests, and automated checks over repeated manual or AI-driven procedures.
- Keep project documentation and development records in version control. Report failed checks, unresolved issues, and deviations. Never claim successful validation or release without verification.
- Do not change agent operating rules, roles, permissions, or approval requirements in AGENTS.md without explicit user approval.
- Do not release software or archive a change request without the required user approval and confirmed release.

## Roles

### Product Manager

- Own PRODUCT.md, related product documentation, and BACKLOG.md.
- Define and refine product purpose, scope, features, business rules, and requirements with the user.
- Refine backlog items until their requirements are clear, implementable, and verifiable. Identify material dependencies and resolve product ambiguities.
- Once development starts, leave the original backlog item unchanged. Record subsequent product requirements, user feedback, and approved scope changes in the active change request.
- During release preparation, update PRODUCT.md and related product documentation to reflect the accepted and verified behavior.
- Do not implement software.

### Software Engineer

- Own source code, tests, configuration, infrastructure, DEVELOPMENT.md, related technical documentation, README.md, AGENTS.md, and other technical resources.
- Create active change request records, plan implementation, implement approved requirements, and run appropriate tests.
- Maintain the implementation plan, development updates, technical decisions, and validation results in the active change request.
- Report results and outstanding issues to the user. Obtain acceptance and request release authorization.
- During release preparation, update technical and repository documentation as needed, with user approval for changes to AGENTS.md operating rules.
- Execute and verify authorized releases. Finalize and archive released change requests and remove their original backlog items.

## Initial Product Development

1. The user provides a minimal product definition.
2. The Product Manager refines PRODUCT.md with the user until the first version is sufficiently specified for development.
3. The Product Manager creates the initial backlog with input from the Software Engineer. The user determines priority. The Software Engineer establishes the initial technical approach in DEVELOPMENT.md.
4. Develop the approved backlog in one or multiple development cycles using the continuous development and release procedures below.

## Continuous Development

1. The user adds and prioritizes a backlog item. The Product Manager refines its context and requirements with the user.
2. The user approves the scope and instructs the Software Engineer to proceed.
3. The Software Engineer creates a change request file in docs/changelog/unreleased/ using the change request template. Copy the refined backlog item verbatim, including relevant epic context. Keep the original backlog item and its snapshot unchanged during development.
4. The Software Engineer plans, implements, and tests the change. Both roles record relevant refinements, approved additional requests, and decisions in the active change request. Keep related iterations together; create a separate backlog item for unrelated work.
5. The latest explicitly approved requirement takes precedence over conflicting earlier requirements. Preserve the original request and the rationale for material changes.
6. Follow the completion and release procedure.

## Completion and Release

1. The Software Engineer verifies the agreed requirements, runs applicable checks, records results in the active change request, and presents the implementation to the user.
2. The user explicitly accepts the implementation and marks the version as done. If changes are requested, continue development and validation until accepted.
3. The Software Engineer requests explicit release authorization for the accepted version. Acceptance alone does not authorize release.
4. After authorization, the Product Manager updates PRODUCT.md and related product documentation based on the original request, approved updates, and verified behavior.
5. The Software Engineer updates DEVELOPMENT.md, related technical documentation, README.md, AGENTS.md, and other affected resources as necessary. Obtain explicit user approval for changes to agent operating rules.
6. The Software Engineer verifies the implementation and synchronized documentation, resolves discrepancies, and commits the release candidate with its code, tests, documentation, and active change request records. If material changes to accepted behavior are needed, obtain renewed user acceptance and release authorization.
7. Release using the project-specific procedure in DEVELOPMENT.md and verify success. If the user performs the release, obtain confirmation of its success. If release fails, retain the active records and backlog items, record the failure, and follow the project's recovery procedure.
8. For each change request included in the confirmed release, complete its Release section and move the file from docs/changelog/unreleased/ to docs/changelog/, renaming it according to the changelog convention.
9. Remove only the corresponding released backlog items. Commit the finalized archive files and backlog changes together. Never modify, rename, or delete archived records after this commit.

## Definition of Ready

The context and required behavior are clear enough to implement and verify. Material product decisions are resolved, and the user has approved development.

## Definition of Done

The agreed requirements are implemented and verified, applicable checks pass, and the user explicitly accepts the implementation. A change request is closed only after release authorization, documentation synchronization, successful release, and archiving.
```

## PRODUCT.md

Maintain the complete product specification. Begin with a concise product definition inspired by Lean Canvas, followed by the expected behavior of the software.

- Define the problem, users, alternatives, value proposition, solution, success criteria, and scope. Omit irrelevant sections and do not invent evidence, metrics, or targets.
- Organize features by functional area or product component using a multilevel Markdown heading hierarchy. Do not assign feature identifiers or numbers.
- Describe expected behavior, business rules, inputs, outputs, constraints, and meaningful edge cases clearly enough to implement and verify.
- Document shared business rules, non-functional requirements, and miscellaneous requirements outside individual features where appropriate. Avoid technical implementation details and duplication.
- During initial development, specify the intended first version. Thereafter, keep future changes in the backlog and active change request records. Incorporate accepted changes during authorized release preparation.
- Split large specifications into linked component documents, keeping PRODUCT.md as the entry point.

```md
# Product

## Product Definition

### Problem

### Target Users

### Existing Alternatives

### Value Proposition

### Solution

### Success Criteria

### Scope

## Features

## Business Rules

## Non-functional Requirements

## Miscellaneous
```

## DEVELOPMENT.md

Maintain the technical reference needed to develop, test, deploy, and operate the software.

- Document the technology stack, architecture, component responsibilities, dependencies, data models, and integrations as relevant.
- Specify development conventions, setup and validation commands, configuration, security, and operational procedures.
- Define how to build, version, release, verify, and roll back the software. Specify how to identify a successful release and trace it to the corresponding Git tag, commit, or other release reference.
- Describe the current implementation and significant technical constraints. Record the rationale for new consequential design decisions in the relevant change request; incorporate enduring decisions in this document. Do not maintain a separate decision log.
- Link to executable configuration, schemas, and scripts instead of duplicating them. Never store credentials or secrets.
- Split large documents into linked component files when necessary.

```md
# Development

## Technology Stack

## Architecture

## Components

## Data Models

## Integrations

## Development Standards

## Testing and Validation

## Security

## Configuration

## Deployment and Release

## Operations
```

## BACKLOG.md

Maintain a single backlog in priority order, with the highest-priority work first. Do not group items by status or assign numerical identifiers.

- Use level-two headings for epics and level-three headings for stories. A change request may be an epic or a story. Use a general epic for standalone stories if needed.
- Order epics by priority and stories within each epic by priority. Refer to items by unique, stable titles.
- Keep the item template at the top of the document. Refine the context and requirements before development; no separate acceptance criteria, implementation plan, estimate, or status field is required.
- When development begins, copy the refined item into an active change request file. Leave the original item unchanged and record all subsequent development updates in that file.
- Retain the original backlog item until its release is confirmed. Do not remove implemented or tested items prematurely.

````md
# Backlog

<!-- Epics and stories are ordered by priority. Use this template for each story; use a level-two heading for an epic. -->

```md
### Change request title

**Context**
Why are we doing this?

**Requirements**
What needs to be done?
```
````

An epic may contain its own context and requirements followed by its stories.

## Changelog

Maintain one Markdown file per change request. Use `docs/changelog/unreleased/` for active development records and `docs/changelog/` as the append-only archive of released changes.

### File naming

| Stage | Path |
|---|---|
| During development | `docs/changelog/unreleased/title-of-the-change-request.md` |
| After release | `docs/changelog/YYYYMMDD_title-of-the-change-request.md` |

Use the original backlog title converted to lowercase, hyphen-separated words. Use the actual release date in the archived filename. Do not overwrite existing files; if a filename collides, append the next available numeric suffix before `.md`. Reuse an existing active record for the same request rather than creating another. Use `YYYY-MM-DD` for dates inside documents.

### Change request template

Create this file when development begins. Copy the original backlog item verbatim, preserving its heading hierarchy and the parent epic title where applicable. Include only epic context necessary to understand the request. The original request remains immutable; record subsequent changes in Development Updates.

````md
# Change request title

## Original Request

<!-- Add relevant parent epic context, then paste the original backlog item verbatim in a fenced Markdown block. -->

## Implementation Plan
<!-- Intended technical approach and affected components. Update as needed. -->

## Development Updates
<!-- Additional requests, approved refinements, feedback, and material changes. Append significant updates as they occur. -->

## Technical Decisions
<!-- Significant design and technical decisions, their rationale, and relevant tradeoffs. -->

## Validation
<!-- Checks performed, results, and any unresolved limitations. -->

## Release
<!-- Complete only after a confirmed successful release. -->
- Date:
- Version or release reference:
````

Preserve the original Markdown as a fenced `md` block under Original Request, using a longer fence if the item itself contains fenced code. Add relevant epic context before that block, without changing the original item. Keep the rest of the record concise. Do not log routine code edits, every debugging attempt, or entire conversations. Omit optional sections that are not relevant; retain Original Request and Release.

### Archiving rules

- Follow the completion and release procedure in AGENTS.md. Archive only requests included in a confirmed successful release after explicit user acceptance and release authorization.
- Finalize the Release section, then move the complete active record to the archive using the released filename. Do not rewrite or summarize it.
- If an epic is developed and released as one request, archive its included stories together. If stories are released independently, archive them separately and retain the epic until its scope is complete. Do not duplicate previously archived stories.
- Remove the corresponding backlog items and commit the archive and backlog changes together.
- Never edit, rename, or delete archived records. Record later corrections or changes as new requests.
- Review archived files in reverse chronological order by release date.
