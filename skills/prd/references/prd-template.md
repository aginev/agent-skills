# PRD template

Copy the skeleton. Replace each `<…>` placeholder. Remove a section that the feature does not have. Short excerpts at the end show the expected level of detail.

---

```markdown
# <Feature name> — PRD

Status: <Draft | In review | Approved> · Created <Mon D, YYYY> · Updated <Mon D, YYYY> · @<author>

## Overview

<Two or three short paragraphs: what the feature is, who uses it, where users see it.
Name the visual reference when there is a prototype.>

<When the feature has several screens, list them:>

- **<Screen>:** <what it is for, in one line>

## Goals and non-goals

Goals:

- <Outcome for the user, not a task>

Success measures:

- <A number or a check for each goal, for example: 90% of editors publish a list without help>

Non-goals for v1:

- <What is deliberately not built, and the reason when it is not obvious>

## Access

<Permission names, and what each one lets a user see and do. What a user without
the permission sees: a hidden menu item, a refusal by direct URL, a read-only view.>

## <Screen or flow 1>

<What it shows, where it opens from, the actions on it.
A table for columns or fields, bullets for the actions and the rules.
The defaults of anything that is new.>

## <Screen or flow 2>

## Settings by section

| Section | Setting | Values (default) | Notes |
| --- | --- | --- | --- |

## <Domain rules, for example: Item source, Limits>

## <Reusable components, when the feature builds something that other screens will use>

<For each component: what it does, the rules for every page that uses it, and its options:>

| Option | Values | Effect |
| --- | --- | --- |

## <API / external contract, when other parties call it>

<The request and response, with examples. The contract rules. The states that the
client shows (loading, success, failure).>

## Loading, caching and cleanup

- **<Concern>:** <rule>

## Saving

<What saves, what blocks a save.>

## Validation rules

Errors block saving. Warnings explain a likely problem but allow saving.

| Rule | Level | Message |
| --- | --- | --- |

Capped inputs: <list each input with its limits>.

## Stored data

<One sentence on the shape. Then a full JSON example with realistic values.>

Field notes:

- `<field>`: <allowed values, null rules, variants not in the example>

## Open questions

<Decisions the team must make before or during the build. Each one is a question,
with the options and the recommended answer when there is one. Remove an item when
it is decided, and move the answer into its section.>

1. **<Question>** <Options. Recommended: <option>, because <reason>.>

## Future improvements

None of these items is in scope for this stage. These may change the layout or the data model when they are picked up:

- [ ] <item>

These add fields without breaking stored data:

- [ ] <item>

## Followup items

<Small actions that are not decisions, for example: update the feature docs.>

- <small open action>
```

---

## Excerpts that show the level of detail

The excerpts come from one example feature: a Featured List that editors put on a page to show a set of items to visitors. Copy the level of detail, not the feature.

Access, short and complete:

```markdown
One permission, `pages:edit`, covers everything in the page editor: settings, media, items and saving.

- A user with `pages:edit` can view and change every Featured List.
- A user without it does not see the page editor at all, neither in the menu nor by direct URL. There is no read-only view.
```

Defaults stated for a new record:

```markdown
A new Featured List starts with these settings:

- Title empty, so Save is refused until one is entered
- Grid arrangement, item limit 12
- Header image and Show more link off
```

A settings row with values, a default and a condition:

```markdown
| Layout | Columns | 1–4 (3) | Grid only |
```

A comparison table when one choice changes many behaviours:

```markdown
|  | Hand-picked | Saved query |
| --- | --- | --- |
| Stored in the list | `source: "manual"` plus the ordered `items` | The query id only, plus `limit` |
| Who decides the items and order | The editor | The backend |
```

Validation rows with a level and the exact message:

```markdown
| Title is empty | Error | The title is required. Save is refused. |
| Grid: item limit is not a multiple of 3 | Warning | Does not make complete rows of 3 on desktop. |
```

An edge case written as a rule, not left to the engineer:

```markdown
- A visitor never sees an item that is archived, also when the item is in a hand-picked list.
- Such an item stays in the list and keeps its place. Its row in the editor is highlighted, so the editor decides to remove or keep it.
```

Request states as numbered steps:

```markdown
1. The list starts in a loading state: placeholder cards fill the first row.
2. The list requests the saved query once with `?limit=`.
3. On success the items replace the placeholders.
4. On failure the list shows "Failed to load items. Try again later."
```
