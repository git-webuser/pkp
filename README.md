# Project Kernel Protocol

Project Kernel Protocol (PKP) is a model-independent project governance protocol for software development.

It defines how a project stores its own rules, decisions, roles, tasks, working state, proposals, ADRs, reviews, logs, and long-term knowledge. The project remains the source of truth; LLMs, humans, local models, and future tools are only executors of roles.

Full draft specification:

- [Project Kernel Protocol RFC v0.1](outputs/project-kernel-protocol-rfc-v0.1.md)

## What This Is

PKP is not an agent framework, SDK, runtime, or model integration layer.

PKP is a file-based project kernel:

- `project-kernel/` stores canonical project state and rules.
- Git stores history and reviewable changes.
- Roles define what each executor may read, change, propose, or review.
- Proposals and ADRs protect important decisions from silent drift.
- Working memory keeps only the minimal current operational state.

The protocol can be used manually first, then automated later.

## Recommended Adoption Path

Use PKP in three stages.

1. Add `project-kernel/` to one real project.
2. Run it manually for several tasks.
3. Extract the repeated executor instructions into Codex, Claude, or other assistant skills only after the structure proves useful.

Do not start by building a large automation layer. The first goal is to make project state explicit, reviewable, and portable between executors.

## Minimal Project Layout

Create this directory in the target project:

```text
project-kernel/
  kernel.yaml
  constitution/
    constitution.md
  roles/
    registry.md
    architect.md
    implementer.md
    reviewer.md
    archivist.md
  templates/
    task.md
    handoff.md
    proposal.md
    adr.md
    review.md
  working-memory/
    current.md
  state/
    ownership.md
    project.md
  knowledge/
    glossary.md
    constraints.md
    roadmap.md
    known-issues.md
  tasks/
    active/
    completed/
    blocked/
  adr/
    active/
    proposed/
    superseded/
    rejected/
  proposals/
    open/
    accepted/
    rejected/
    implemented/
  reviews/
  logs/
  memory/
```

This is enough for manual use. Add schemas, validators, vector indexing, dashboards, or automation only after the basic workflow is stable.

## How To Connect PKP To A Project

### Option A: Copy The Kernel Directory

Use this when the target project should own its own kernel structure.

1. Create `project-kernel/` in the target repository.
2. Copy the minimal layout above.
3. Add project-specific Constitution, roles, ownership rules, and templates.
4. Commit the directory.
5. Tell every executor to read `project-kernel/` entry files before working.

This is the simplest and usually best first adoption mode.

### Option B: Use This Repository As A Reference

Use this when you want the specification to stay separate from project state.

Keep this repository as the protocol reference, then copy only the project-specific `project-kernel/` directory into each product repository.

Recommended split:

```text
pkp.git
  outputs/project-kernel-protocol-rfc-v0.1.md

your-product.git
  project-kernel/
    constitution/
    roles/
    state/
    tasks/
    adr/
    proposals/
```

The protocol repository explains the standard. The product repository owns the live state.

### Option C: Git Submodule Or Subtree

Use this only after the structure stabilizes.

A submodule can be useful if multiple projects must track the same protocol specification, but the live `project-kernel/` state should still belong to each product repository.

Recommended pattern:

```text
your-product.git
  vendor/project-kernel-protocol/   # read-only protocol reference
  project-kernel/                   # live project-specific state
```

Avoid making the live `project-kernel/` directory a shared submodule across projects. That would mix separate project histories and ownership boundaries.

## Add Executor Instructions

Add a short instruction block to the target project's `AGENTS.md`, `CLAUDE.md`, `README.md`, or equivalent executor guidance file.

Example:

```md
## Project Kernel

This repository uses Project Kernel Protocol.

Before starting work:

1. Read `project-kernel/kernel.yaml`.
2. Read `project-kernel/constitution/constitution.md`.
3. Read `project-kernel/working-memory/current.md`.
4. Read the role file assigned for the task under `project-kernel/roles/`.
5. Read only the task, ADR, proposal, and knowledge artifacts directly relevant to the assignment.

Do not load the entire `project-kernel/` directory by default.

The project kernel is the source of truth for project rules, active state, role permissions, ownership, tasks, ADRs, proposals, and reviews.

If a requested change conflicts with Constitution, ownership, or an active ADR, create a Proposal instead of changing the protected decision directly.

Only a human may change the Constitution.
```

## First Files To Write

Start with these files in the target project.

### `project-kernel/kernel.yaml`

```yaml
kind: ProjectKernel
protocol_version: 0.1.0
project_id: pkp:<stable-project-id>
project_name: <project-name>
constitution_ref: constitution/constitution.md
working_memory_ref: working-memory/current.md
ownership_ref: state/ownership.md
role_registry_ref: roles/registry.md
created_by: Human
```

### `project-kernel/constitution/constitution.md`

Define project-level rules that models must not change directly:

- architecture principles
- technical constraints
- coding style
- forbidden practices
- target platforms
- UI and UX principles
- security requirements
- performance requirements

Mark the file as human-owned.

### `project-kernel/working-memory/current.md`

Keep this short. It should contain only:

- active tasks
- current stage
- next role
- active blockers
- current risks

If it becomes long, move durable knowledge into `knowledge/`, `adr/`, `proposals/`, or `memory/`.

### `project-kernel/state/ownership.md`

Define who owns decision categories:

```md
# Ownership

| Decision Area | Owner Role | Change Mechanism |
|---|---|---|
| Architecture | Architect | Proposal -> ADR |
| API | Architect | Proposal -> ADR |
| Security | Security Reviewer | Proposal -> Review/ADR |
| Tests | Tester | Proposal -> Task/Review |
| UX | UX Reviewer | Proposal -> Review |
| Performance | Performance Reviewer | Proposal -> Review/ADR |
| Documentation | Archivist | Direct update unless protected |
| Constitution | Human | Human-only amendment |
```

## Manual Workflow

Use this loop for the first adoption phase:

1. Human creates or approves `constitution/constitution.md`.
2. Orchestrator creates a task in `tasks/active/`.
3. Researcher, Architect, Implementer, Tester, and Reviewers work only through role contracts.
4. Protected changes go through `proposals/open/`.
5. Accepted architectural decisions become ADRs in `adr/active/`.
6. `working-memory/current.md` is updated after each handoff.
7. Archivist periodically moves stale context into `memory/` and flags outdated assumptions.
8. Completed tasks move to `tasks/completed/`.

## When To Commit

Commit `project-kernel/` when:

- creating the initial kernel structure;
- changing Constitution by human decision;
- accepting or superseding an ADR;
- accepting, rejecting, or implementing a Proposal;
- completing a task or review;
- updating ownership or role contracts;
- changing working memory after a meaningful handoff.

For temporary reasoning, scratch notes, or executor-local analysis, do not commit unless the content becomes a project artifact.

## When To Create A Skill

Create a Codex, Claude, or other assistant skill only after the manual workflow is stable.

The skill should not contain project truth. It should contain executor behavior:

- how to detect `project-kernel/`;
- which files to read first;
- how to choose a role;
- how to update working memory;
- how to create tasks, proposals, ADRs, handoffs, and reviews;
- which files are forbidden for non-human changes;
- when to stop and request Human Override.

The split should remain:

```text
Project Kernel = project state, rules, memory, and decisions
Git commit     = durable versioned history
Skill          = executor instructions for using Project Kernel
```

## Adoption Checklist

- [ ] Create `project-kernel/` in the target repository.
- [ ] Add `kernel.yaml`.
- [ ] Add human-owned Constitution.
- [ ] Add role registry and initial role files.
- [ ] Add ownership matrix.
- [ ] Add templates for task, handoff, proposal, ADR, and review.
- [ ] Add minimal working memory.
- [ ] Add executor instructions to `AGENTS.md` or equivalent.
- [ ] Commit the initial structure.
- [ ] Run 3-5 real tasks manually before automating.

## Repository Status

This repository currently contains the draft PKP v0.1 specification. It is intended to be used as a reference while real projects keep their own `project-kernel/` directory inside their own repositories.
