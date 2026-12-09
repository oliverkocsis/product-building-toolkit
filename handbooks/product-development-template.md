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
    ├── backlog/
    │   └── 0000-change-request-title.md
    └── changelog/
        └── unreleased/
```

| Resource | Purpose |
|---|---|
| `README.md` | Project introduction, setup, and quick start. |
| `AGENTS.md` | Agent responsibilities, operating rules, and workflows. |
| `docs/PRODUCT.md` | Authoritative product specification. |
| `docs/DEVELOPMENT.md` | Architecture, technical implementation, and development practices. |
| `docs/backlog/` | Prioritized change request files, ordered by filename prefix. |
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
- [Backlog](docs/backlog/)
- [Changelog](docs/changelog/)
```

## AGENTS.md

Copy the following instructions into the repository root. Agent roles and workflows are defined here; separate agent skills are not required.

````md
# Agent Instructions

## General Rules

- Follow the role requested by the user. Read the relevant repository documentation and existing change request records before starting work.
- Treat docs/PRODUCT.md as the authoritative product specification and docs/DEVELOPMENT.md as the authoritative technical reference. An approved active change request supersedes the affected product requirements for that change only.
- Work within approved scope. Clarify material ambiguities and obtain user approval for material scope or architectural changes.
- Prefer executable scripts, tests, and automated checks over repeated manual or AI-driven procedures.
- Keep project documentation and development records in version control. Report failed checks, unresolved issues, and deviations. Never claim successful validation or release without verification.
- Do not change agent operating rules, roles, permissions, or approval requirements in AGENTS.md without explicit user approval.
- Release only a version the user has explicitly accepted for release. Archive change requests only after confirming the release succeeded.

## Roles

### Product Manager

- Own PRODUCT.md, related product documentation, and the backlog.
- Define and refine product purpose, scope, features, business rules, and requirements with the user.
- Refine backlog items until their requirements are clear, implementable, and verifiable. Identify material dependencies and resolve product ambiguities.
- Once development starts, leave the original backlog item unchanged. Record subsequent product requirements, user feedback, and approved scope changes in the active change request.
- During release preparation, update PRODUCT.md and related product documentation to reflect the accepted and verified behavior.
- Do not implement software.

### Software Engineer

- Own source code, tests, configuration, infrastructure, DEVELOPMENT.md, related technical documentation, README.md, AGENTS.md, and other technical resources.
- Create active change request records, plan implementation, implement approved requirements, and run appropriate tests.
- Maintain the implementation plan, development updates, technical decisions, and validation results in the active change request.
- Present the verified implementation and any outstanding issues for a single review. Ask the user to accept the implementation for release.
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
3. The Software Engineer creates a change request file in docs/changelog/unreleased/ using the [change request template](#change-request-template). Copy the refined backlog item verbatim, including any context needed to understand it. Keep the original backlog item and its snapshot unchanged during development.
4. The Software Engineer plans, implements, and tests the change. Both roles record relevant refinements, approved additional requests, and decisions in the active change request. Keep related iterations together; create a separate backlog item for unrelated work.
5. The latest explicitly approved requirement takes precedence over conflicting earlier requirements. Preserve the original request and the rationale for material changes.
6. Follow the completion and release procedure.

## Completion and Release

1. The Software Engineer verifies the agreed requirements, runs applicable checks, and records the results in the active change request. Present the implementation and verification results in one review request. Ask the user to accept the implementation for release and state that acceptance authorizes documentation updates, commits, pushes, merges required by the project, release, and closeout.
2. Wait for explicit acceptance before starting release preparation. If the user requests changes, implement and verify them, then present the updated version for acceptance. Once the user accepts, carry out the remaining steps without a separate release approval.
3. The Product Manager incorporates the accepted changes into PRODUCT.md and related product documentation based on the original request, approved updates, and verified behavior.
4. The Software Engineer updates DEVELOPMENT.md, related technical documentation, README.md, AGENTS.md, and other affected resources as necessary. Obtain explicit user approval for changes to agent operating rules.
5. The Software Engineer verifies the implementation and synchronized documentation, resolves discrepancies, and commits the release candidate with its code, tests, documentation, and active change request records. If material changes to accepted behavior are needed, verify the updated version and return it for review and acceptance under steps 1 and 2.
6. Follow the project-specific procedure in DEVELOPMENT.md to push and merge the release candidate, release it, and verify success. If the user performs the release, obtain confirmation of its success. If release fails, retain the active records and backlog items, record the failure, and follow the project's recovery procedure.
7. For each change request included in the confirmed release, complete its Release section and move the file from docs/changelog/unreleased/ to docs/changelog/, renaming it according to the changelog convention.
8. Remove only the corresponding released backlog items. Commit the finalized archive files and backlog changes together, then push and merge that commit according to the project's workflow. Never modify, rename, or delete archived records after this commit.

## Definition of Ready

The context and required behavior are clear enough to implement and verify. Material product decisions are resolved, and the user has approved development.

## Definition of Done

The agreed requirements are implemented and verified, applicable checks pass, and the user explicitly accepts the implementation for release. A change request is closed after the documentation is synchronized, the release is verified, and the archive and backlog updates are committed and integrated.

## Change Request Template

Under Original Request, add only the additional context needed to understand the request. Paste the backlog item verbatim in a fenced `md` block. Use a longer fence if the item itself contains fenced code. Keep the rest of the record concise and focus on significant updates, decisions, and validation results. Always include Original Request and Release. Include other sections as needed.

```md
# Change request title

## Original Request

<!-- Add relevant context, then paste the original backlog item verbatim in a fenced Markdown block. -->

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
```
````

## PRODUCT.md

Maintain the complete product specification. Begin with a concise product definition inspired by Lean Canvas, followed by the expected behavior of the software.

- Define the problem, users, alternatives, value proposition, solution, success criteria, and scope. Omit irrelevant sections and do not invent evidence, metrics, or targets.
- Organize features by functional area or product component using a multilevel Markdown heading hierarchy. Do not assign feature identifiers or numbers.
- Describe expected behavior, business rules, inputs, outputs, constraints, and meaningful edge cases clearly enough to implement and verify.
- Document shared business rules, non-functional requirements, and miscellaneous requirements outside individual features where appropriate. Avoid technical implementation details and duplication.
- During initial development, specify the intended first version. Thereafter, keep future changes in the backlog and active change request records. Incorporate changes into the specification once the user accepts them for release.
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
- Define how to build, version, release, verify, and roll back the software. Document the branch, push, and merge procedures for the release candidate and the closeout commit. Specify how to identify a successful release and trace it to the corresponding Git tag, commit, or other release reference.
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

## Backlog

Maintain the backlog as a small number of files in `docs/backlog/`, not one file per change request. Group related change requests in the same file, in any number; use a general file for unrelated ones if needed.

- Name each file `NNNN-title.md`, using a four-digit, zero-padded priority prefix and the title converted to lowercase, hyphen-separated words. Order files by their prefix, lowest number first, highest priority first.
- Start new files on round multiples of 100 (`0000`, `0100`, `0200`, ...), leaving room to insert later without renaming existing files.
- To insert a file between two existing ones, pick an unused integer between their prefixes, splitting the gap (e.g. between `0100` and `0200`, use `0150`; between `0100` and `0150`, use `0125`). Renumber the affected files only when no integer remains between two neighbors.
- Within a file, use one level-two heading per change request, in priority order, highest first, using the item template below. A change request can be of any size. Reduce detail for lower-priority change requests further down the file; do not over-specify work that is not yet ready to start.
- Refine the context and requirements of a backlog item before development; no separate acceptance criteria, implementation plan, estimate, or status field is required.
- When development begins, copy the refined backlog item into an active change request file. Leave the original item in its backlog file unchanged and record all subsequent development updates in the change request.
- Retain the original item in its backlog file until its release is confirmed. Do not remove implemented or tested items prematurely. Delete a backlog file only once it has no remaining items.

```md
## Change request title

**Context**
Why are we doing this?

**Requirements**
What needs to be done?
```

## Changelog

Maintain one Markdown file per change request. Use `docs/changelog/unreleased/` for active development records and `docs/changelog/` as the append-only archive of released changes.

### File naming

| Stage | Path |
|---|---|
| During development | `docs/changelog/unreleased/title-of-the-change-request.md` |
| After release | `docs/changelog/YYYYMMDD_title-of-the-change-request.md` |

Use the original backlog title converted to lowercase, hyphen-separated words. Use the actual release date in the archived filename. Do not overwrite existing files; if a filename collides, append the next available numeric suffix before `.md`. Reuse an existing active record for the same request rather than creating another. Use `YYYY-MM-DD` for dates inside documents.

### Change request template

When development begins, create the change request record using the template embedded in the project's `AGENTS.md`.

### Archiving rules

- Follow the completion and release procedure in AGENTS.md. Archive only requests the user accepted for release and that were included in a confirmed successful release.
- Finalize the Release section, then move the complete active record to the archive using the released filename. Do not rewrite or summarize it.
- If multiple change requests from the same backlog file are developed and released together, archive them together. If they are released independently, archive them separately and retain the file until its remaining change requests are released. Do not duplicate previously archived change requests.
- Remove the corresponding backlog items, commit the archive and backlog changes together, and integrate the commit following the project's workflow.
- Never edit, rename, or delete archived records. Record later corrections or changes as new requests.
- Review archived files in reverse chronological order by release date.
