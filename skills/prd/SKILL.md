---
name: prd
description: Write or update a product requirements document (PRD) for a feature through a one-question-at-a-time interview, with prototypes and an optional task split. Use this whenever the user wants to start, draft, write, plan or spec a new feature as a PRD, product spec or requirements doc, says "new PRD", "write the requirements for X", "let's spec X", wants to change an existing PRD, or wants a PRD broken into tasks — even if they do not say "PRD". Not for code-level design docs or implementation plans of an already-specified feature.
---

# PRD

Turn a feature idea into a PRD that product, design and engineering can all build from. The PRD says what the feature does for its users and what it stores. It does not say how the code is structured.

The reference shape is in `references/prd-template.md`. The task split shape is in `references/tasks-template.md`. Read the template before you write each file.

## Files

Each feature has its own folder. All the files for the feature go in it:

```
docs/prd/<feature-slug>/
  <feature-slug>.prd.md      # the PRD
  <feature-slug>.tasks.md    # the task split, when the user asks for it
  prototypes/                # one HTML file for each screen, when the user asks for them
    <screen>.html
```

Links between these files use relative paths, so the folder can move as one unit.

Use one tasks file. Split it only when the PRD is built in separate parts, such as release phases or milestones that are planned at different times. Then name each file `<feature-slug>.<part>.tasks.md`, for example `<feature-slug>.v1.tasks.md`, and link all of them from the PRD. Keep the `.tasks.md` suffix, so a search for `*.tasks.md` finds every tasks file.

## PRD folder

The default PRD folder is `docs/prd/`. The `docs/prd/` paths in this skill mean the PRD folder of the project.

Find it in this order:

1. The project's agent instruction file (`AGENTS.md`, `CLAUDE.md` or similar) has a line `PRD folder: <path>`. Use that path.
2. `docs/prd/` exists. Use it.
3. Neither exists, so this is the first PRD in the project. Ask the user: "PRDs go in `docs/prd/`. Do you want another folder?"
   - When the user gives another folder, add the line `PRD folder: <path>` to the project's agent instruction file. When the project has more than one such file, ask which one. Tell the user that you added the line.
   - When the user keeps `docs/prd/`, record nothing. The folder exists after the first PRD, so rule 2 finds it next time.

## Workflow

Do not commit. The user decides when to commit.

1. **Context.** Before the first question:
   - Find the PRD folder (see "PRD folder" above). List it, and read one existing `*.prd.md` to copy its tone and its level of detail. When the folder for this feature already exists, read it and ask the user whether to continue that PRD or start a new one. To continue it, follow "Change an existing PRD" below.
   - Read `CONTEXT.md` (the domain glossary), the agent instruction files (`AGENTS.md`, `CLAUDE.md` or similar) and the docs rules when they exist. Use their terms in the PRD.
   - Look for code and docs that the feature touches: existing screens, tables, permissions and components that it can reuse. This turns questions into proposals ("The product list already hides archived items. Should the picker use the same rule?").
2. **Interview.** Ask one question per message. Give your recommended answer and the reason in one line. Where the choices are clear, offer them as options. Work from broad to detailed:
   - The problem, the users (end users, admins, other systems), and how to measure success: a number or a check for each goal
   - Goals and non-goals for this version
   - Access: who can see it and who can change it, and the permission names
   - The screens or flows, one at a time: what each shows and what each action does
   - Settings: the values, the defaults and the limits
   - What is stored, and the shape of each record
   - Validation: what blocks a save (an error) and what only warns (a warning)
   - States: loading, empty, failure, caching, cleanup, audit
   - What is deliberately left for later

   Stop asking when the answers cover every section of the template. Do not ask about a part of the template that the feature does not have. Remove that section.
3. **Outline.** Show the section headings with one line each. Get a yes before you write the full PRD. A wrong structure is cheaper to fix here.

   Also list what you would still have to assume. When more than about five assumptions are left, ask about them first, one at a time, before you write. An assumption that you write down reads as a decision, and reviewers often miss it. Ask about the ones that change the data model, access or the screens first. Small assumptions (button text, message wording) can stay marked **(assumption)**. A decision that the user cannot make now goes to Open questions.
4. **Write** `docs/prd/<feature-slug>/<feature-slug>.prd.md` from the template, with `Status: Draft`. Create the folder when it does not exist.
5. **Review.** Set `Status: In review`. Ask for a review, one section or one topic at a time. Edit the file after each answer. When the user approves the PRD, set `Status: Approved` and the updated date.
6. **Prototypes.** When the feature has screens, offer prototypes after the review. Build them when the user says yes. A prototype is the visual reference. The PRD stays the source of truth for rules and data.
   - Default: one self-contained HTML file for each screen, at `docs/prd/<feature-slug>/prototypes/<screen>.html`. Put the CSS and the JavaScript inline and use sample data, so the file opens in a browser with no build step.
   - When your environment has a prototyping skill or a tool that publishes pages, you can use it. Ask the user first when the tool makes the page available outside the repo.
   - Link each prototype from its section ("see the [Editor prototype](prototypes/editor.html)"). Use a relative path for a file in the repo, and the full URL for a published page. Each prototype shows a link back to the PRD at the top.
   - A prototype does not add rules. When building one shows a rule that the PRD does not have, ask the user, add the rule to the PRD, then build it into the prototype.
7. **Tasks, only when the user asks, and only when the PRD has `Status: Approved`.** Write `docs/prd/<feature-slug>/<feature-slug>.tasks.md` from `references/tasks-template.md`.
8. **Repo rules.** When the agent instruction files or the docs say that a feature change also updates other docs (a feature catalog, page docs, generated coverage), say which docs and offer to do it.

## Change an existing PRD

- Read the PRD, its tasks files and its prototypes before you ask the first question.
- Ask about the change one question at a time, as in the interview. Edit only the sections that the change touches.
- When the PRD has `Status: Approved`, set it back to `Status: In review`. Set `Status: Approved` again only when the user approves the change.
- Update the updated date.
- When an Open question is decided, remove it and write the answer into its section.
- When a tasks file exists, find the tasks that the change touches. Update them, or add new tasks, and tell the user which tasks changed. When a task is checked in the Progress list, it is done: add a new task for the change, and do not edit the done task.
- When a prototype shows the changed behaviour, update the prototype, or tell the user that it is out of date.

## Writing rules

Write in Simplified Technical English (ASD-STE100 style). A PRD is read by people with different first languages and by agents that build from it. Short, literal sentences leave less room for two people to read different requirements.

- One idea per sentence. Active voice. Present tense: "Save writes `order`", not "Save will be writing the order".
- Write about what users see and do: end users, admins, editors. Do not name classes or modules. Exceptions: names that are part of the contract, such as permissions, stored field names, endpoints and component names that are reused.
- Use one term for each thing in the whole document. When the glossary has a term, use that term.
- State every default and every limit with its number: "Item limit 3–60 (12)". Do not write "a sensible default".
- Use a table when items share the same attributes (settings, columns, validation rules, limits). Use bullets for rules. Use paragraphs only for the overview and for explanations.
- Show stored data as a JSON example with realistic values, plus field notes for the cases that the example does not show (`null` when empty, other variants). The example is the contract between the frontend and the backend. Prose about JSON drifts.
- Mark a decision that is not confirmed with **(assumption)**. Do not write it as fact.
- Do not invent requirements to fill a section. Ask the user, or remove the section.

## Why the template has these sections

Keep a section when it applies, and keep it in this order. Readers then find the same things in the same place in every PRD.

- **Goals and non-goals.** Non-goals stop scope creep during the build. "Out of scope for v1" is an answer that people can point to.
- **Success measures.** A number or a check tells the team when the feature works. "Users like it" does not.
- **Access.** Permissions are easy to forget and expensive to add later.
- **One section for each screen or flow.** Each one maps to the work of one person and to one prototype.
- **Validation rules with a level.** An error or a warning is a product decision. When the PRD does not make it, the engineer guesses.
- **Stored data.** This fixes the contract, so frontend and backend tasks can run in parallel.
- **Open questions.** A decision that is not made yet goes here as a question with its options, not under Followup items. Readers then see at once what still blocks the build. Remove the section when it is empty.
- **Future improvements in two lists.** One list for items that may change the layout or the data model, and one for items that only add fields. This tells the team which items to think about now.
- **Followup items.** Small open actions that are not requirements and not decisions.
