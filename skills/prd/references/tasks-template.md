# Tasks template

The tasks file splits an approved PRD into tasks that people or agents can take. The goal is the most parallel work with the fewest blocking edges.

## How to split

- **T0, contracts first.** One small task with no behaviour: constants, schemas and types, DTOs, tables and the migration, and the interfaces that the other tasks call. When T0 is merged, the tasks of wave 1 can run in parallel without waiting for each other. Keep T0 small, because everything waits for it.
- **Wave 1: independent pieces.** Each one is built against the T0 contracts. Typical pieces are one API, one UI component, one page and one background job.
- **Later waves: assemblies.** For example, the editor page that puts the wave-1 components together, or the public page that reads the API.
- **One task, one owner, one reviewable change.** Split a task that touches unrelated areas. Merge two tasks that cannot be tested apart.
- **Each task ends with "Done when:"**, a check that someone can verify: the tests that cover it, or a behaviour to show.
- **Progress list at the top.** One checkbox for each task. Check a box only when the task is merged and its "Done when" check passes. A checked task is closed: a later change gets a new task. A task heading cannot hold a checkbox that renders, so the list is separate.
- Before you split, look at the code. List the existing code that tasks must reuse or must not break. This section saves each task from searching again.

## Skeleton

~~~markdown
# <Feature name> — tasks

Task split of [<feature-slug>.prd.md](<feature-slug>.prd.md). Task 0 is small and goes first: it fixes every contract, so the tasks in wave 1 can run in parallel without waiting for each other.

```
T0 Contracts ──┬── T1 <name> ─────────┐
               ├── T2 <name> ─────────┼── T5 <assembly>
               ├── T3 <name> ─────────┤
               └── T4 <name>
```

## Progress

- [ ] T0 — Contracts and data model
- [ ] T1 — <name>
- [ ] T2 — <name>
- [ ] T3 — <name>
- [ ] T4 — <name>
- [ ] T5 — <assembly name>

## Existing code to reuse or know about

- `<path>`: <what it does, and how the tasks use it or must leave it alone>

## Wave 0

### T0 — Contracts and data model

- <constants>
- <schemas, types, DTOs>
- <tables and migration>
- <interfaces other tasks call>

Done when: <build and typecheck pass; the schema parses the PRD examples>.

## Wave 1 — all parallel after T0

### T1 — <name>

- <scope bullets, linked to PRD sections>

Done when: <verifiable check>.

## Wave 2

### T5 — <assembly name>

Needs: T1, T2, T3.

- <scope bullets>

Done when: <verifiable check>.
~~~
