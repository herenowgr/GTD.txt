# GTD.txt

**Getting Things Done, in plain text.**

GTD.txt is an open format that keeps [todo.txt](https://github.com/todotxt/todo.txt) for actions and adds plain-text lists for projects, waiting items, and the rest of a GTD workflow. You can start with your existing `todo.txt` and add other lists as you need them.

## Design principles

- Plain text, readable and editable by humans.
- One record per line.
- One file per GTD list, not per project, context, or date.
- Reuse todo.txt syntax wherever possible.
- Add metadata only when it serves a purpose.
- No required database, account, application, or synchronization service.
- Define the format and its meaning, not a particular user interface.

## The files

GTD.txt defines the following nine lists. A missing file is equivalent to an empty list. Create a file when you first need to write to that list.

| File | Purpose |
| --- | --- |
| `inbox.txt` | Unprocessed thoughts, ideas, and commitments |
| `todo.txt` | Actions and subtasks |
| `projects.txt` | Active projects and their desired outcomes |
| `waitingfor.txt` | Items awaiting someone or something else |
| `somedaymaybe.txt` | Possibilities that are not active commitments |
| `ticklers.txt` | Items to reconsider on a future date |
| `reference.txt` | Non-actionable information and pointers |
| `horizons.txt` | Areas of focus, goals, vision, purpose and principles |
| `done.txt` | Archived completed and cancelled records |

A calendar can be managed separately and requires no dedicated GTD.txt file. Linked files belong in a `files/` folder next to the lists (see [Links and files](#links-and-files)), and checklists in an optional `checklists/` folder (see [Optional checklists](#optional-checklists)).

## The workflow

1. **Capture:** put new inputs in `inbox.txt`.
2. **Clarify:** decide what each input means and whether it requires action.
3. **Organize:** move it to the appropriate list, or discard it if unnecessary.
4. **Reflect:** regularly review actions, projects, waiting items, deferred ideas, and horizons.
5. **Engage:** choose an available action based on context, time, energy, and priority.

The weekly review is a practice, not an additional file or metadata field. It needs no file, but you can guide it with an optional checklist (see [Optional checklists](#optional-checklists)).

## The todo.txt foundation

An ordinary todo.txt entry is already valid:

```txt
(A) 2026-12-10 Call the electrician +home_renovation @phone
2026-12-10 Buy groceries @shopping
```

GTD.txt inherits the following conventions:

| Element | Example | Meaning |
| --- | --- | --- |
| Priority | `(A)` | Optional uppercase priority A–Z at the start of an open task |
| Creation date | `2026-12-10` | Optional date following priority, or at the beginning if no priority exists |
| Project | `+home_renovation` | Project membership |
| Context | `@phone` | Execution context |
| Completion | `x` | Closed record marker at the beginning of a line |
| Metadata | `key:value` | Extensible structured information |

Creation dates are recommended for all records, but remain optional for compatibility with todo.txt. Dates use `YYYY-MM-DD`. Project and context names are case-sensitive, contain no whitespace, and may be chosen freely. A record can belong to multiple projects and contexts.

## The lists in practice

### Inbox

`inbox.txt` is a capture point. Raw entries need no structure.

```txt
2026-12-10 Renew passport
2026-12-10 Idea for a podcast
2026-12-10 Ask about the electricity bill
```

### Actions

`todo.txt` holds actions and may include closed records from existing todo.txt files. A successfully completed record can satisfy a dependency in either `todo.txt` or `done.txt`.

```txt
(A) 2026-12-10 Call the venue +new_years_eve @phone due:2026-12-20 est:10m
2026-12-10 Buy decorations +new_years_eve @shopping
2026-12-10 Prepare playlist +new_years_eve @computer @lowenergy
```

Next Actions are the available open actions in this file. An action is unavailable if its threshold date is in the future, a dependency is unsatisfied, it has open subtasks, or any project it belongs to is blocked by a dependency.

### Contexts

Contexts describe the conditions under which an action can be done. Use tags such as `@home` for a place, `@phone` for a tool, or `@shopping` for a situation. When choosing a next action, use the contexts that fit your current situation.

```txt
2026-12-10 Call the electrician +home_renovation @phone
2026-12-10 Sort family photos @home @computer
```

At least one context per action is recommended. An action can have multiple contexts. Contexts remain optional for compatibility with todo.txt. Context names are case-sensitive and contain no whitespace.

#### Optional `contexts.txt` file

Keep a list of reusable contexts in an optional `contexts.txt` file, one `@context` per line. Refer to it when tagging actions, and add new contexts you want to reuse.

```txt
@home
@phone
@shopping
```

#### Energy

You can add a second context to indicate how much energy an action requires. This helps you choose an action that fits your available energy. For example, `@computer` identifies the tool and `@highenergy` indicates the energy required.

```txt
2026-12-10 Sort family photos @computer @lowenergy
2026-12-10 Draft the proposal @computer @highenergy
```

### Projects

In `projects.txt`, each entry describes a desired outcome and has exactly one project tag. The tag must be unique among active projects.

```txt
2026-12-10 Host a memorable New Year's Eve party +new_years_eve
2026-12-10 Kitchen renovation +kitchen
```

Actions and waiting items can belong to more than one project. A `+project` tag links to the active project with that exact tag, if one exists. Tags without a matching active project remain valid, including tags imported from todo.txt. A project needs an `id:` only if another record refers to it by ID.

An active project should have at least one available next action or an outstanding Waiting For item. A project without either deserves review. Projects are completed manually: finishing every action does not necessarily mean that the desired outcome has been achieved.

### Waiting For

`waitingfor.txt` records outstanding commitments and anticipated responses.

```txt
2026-12-10 Receive venue confirmation +new_years_eve who:Maria due:2026-12-18
2026-12-10 Receive replacement charger who:Supplier
```

The creation date can record when the waiting period began. `who:` identifies the responsible person or organization, and `due:` may record a deadline.

### Someday / Maybe

`somedaymaybe.txt` holds possibilities without a present commitment.

```txt
2026-12-10 Learn Italian
2026-12-10 Visit Japan
2026-12-10 Start a podcast
```

### Ticklers

`ticklers.txt` is a single date-based reminder list.

```txt
2026-12-10 Renew insurance t:2027-01-10
2026-12-10 Consider summer travel plans t:2027-03-01
```

When its threshold date arrives or passes, the record returns to `inbox.txt` for clarification. A tickler is a reminder to reconsider something, not necessarily an action or deadline.

### Reference

`reference.txt` holds information that does not require action.

```txt
2026-12-10 Electricity provider contact information
2026-12-10 Appliance warranty file:files/warranty.pdf
2026-12-10 Documentation url:https://example.org/docs
```

### Horizons of Focus

`horizons.txt` contains straightforward statements marked with their horizon.

```txt
2026-12-10 Maintain physical and mental wellbeing h:2
2026-12-10 Build financial independence h:3
2026-12-10 Create a sustainable independent business h:4
2026-12-10 Live with integrity and curiosity h:5
```

| Horizon | Focus | Location |
| --- | --- | --- |
| 0 | Actions | `todo.txt` |
| 1 | Projects | `projects.txt` |
| 2 | Areas of focus and responsibility | `horizons.txt` |
| 3 | Goals | `horizons.txt` |
| 4 | Vision | `horizons.txt` |
| 5 | Purpose and principles | `horizons.txt` |

Horizons do not require IDs, parent relationships, or links to projects. They provide perspective rather than a mandatory hierarchy.

## Metadata extensions

All fields are optional unless needed to express a particular record's meaning (for example, a tickler needs `t:` and a horizon statement needs `h:`).

In a `key:value` field, the first colon separates the key from the value. The value may contain additional colons.

| Key | Example | Meaning |
| --- | --- | --- |
| `id:` | `id:12` | Stable, globally unique identifier |
| `parent:` | `parent:12` | Parent task identifier |
| `after:` | `after:1,2` | Prerequisites that must all be completed |
| `t:` | `t:2026-12-15` | Threshold or activation date |
| `due:` | `due:2026-12-20` | Completion deadline |
| `rec:` | `rec:1w` | Recurrence interval |
| `est:` | `est:30m` | Estimated duration |
| `who:` | `who:Maria` | Person or organization being waited on |
| `h:` | `h:2` | Horizon number (2–5) |
| `url:` | `url:https://example.org` | External web link |
| `file:` | `file:files/plan.pdf` | Local file or notes |
| `status:` | `status:cancelled` | Cancelled rather than completed |
| `from:` | `from:projects` | Archive source other than todo.txt |

### IDs on demand

An identifier is necessary only when another record refers to it. IDs must be unique across the entire collection, remain stable when records move between lists, remain present in the archive, and never be recycled.

### Subtasks

```txt
2026-12-10 Prepare presentation +conference id:10
2026-12-10 Collect information +conference parent:10 id:11
2026-12-10 Create slides +conference parent:10 after:11 id:12
2026-12-10 Rehearse presentation +conference parent:10 after:12
```

A child may itself be a parent. No indentation or fixed nesting depth is needed. An open subtask keeps its parent unavailable. Completing or cancelling the subtask resolves that blocker. A cancelled record does not satisfy an `after:` dependency. Resolving all subtasks leaves the parent open for manual completion.

### Dependencies

```txt
2026-12-10 Buy paint id:21
2026-12-10 Paint bedroom after:21 id:22
2026-12-10 Move furniture back after:22
```

Multiple prerequisites use a comma-separated list, as in `after:21,22`. Every referenced prerequisite must be successfully completed. A cancelled or missing prerequisite does not satisfy a dependency.

Dependencies may also reference projects:

```txt
2026-12-10 Renovate kitchen +kitchen id:30
2026-12-10 Host housewarming party +housewarming after:30
```

### Circular blockers

To detect cycles among open records, treat each of these relationships as a directed blocker: a record to an open `after:` prerequisite, a parent to an open subtask, and an action to any active project it belongs to that has an unsatisfied `after:` dependency. Include all three relationships when checking for cycles. Every record in a cycle is blocked. Other records follow the usual availability rules.

For example, a subtask cannot become available if its `after:` prerequisite is its own parent. An action also cannot become available if its project depends on that action. Adjust the relationships to resolve the cycle.

### Dates and recurrence

`t:` means *not before*; `due:` means *no later than*. A past due date makes an action overdue but does not make it unavailable.

```txt
2026-12-10 Renew insurance t:2027-01-01 due:2027-01-15
2026-12-10 Water plants rec:3d
2026-12-10 Review commitments rec:1w
2026-12-10 Pay rent due:2027-01-01 rec:+1m
```

Recurrence intervals use a positive integer followed by `d` (days), `w` (weeks), `m` (months), or `y` (years).

- `rec:1w`: calculate the next occurrence from actual completion.
- `rec:+1w`: calculate the next occurrence from the previous scheduled date.

Successful completion of a record with a valid `rec:` creates one next occurrence. Cancellation creates none. For strict recurrence, the previous scheduled date is `due:` if present, or `t:` otherwise. A strict recurrence without either field is invalid and does not generate an occurrence.

Write the calculated date to `due:` if the completed record had a deadline. Otherwise write it to `t:`, even if the completed record had neither field. When the completed record had both dates, shift `t:` by the same number of calendar days as `due:` to preserve the interval between them. Availability follows the usual rules. A new occurrence with a future `t:` stays unavailable until that date, while a deadline by itself does not delay availability.

For example, completing `Water plants rec:3d` on December 10 produces a new occurrence with `t:2026-12-13`. Completing `Renew permit t:2026-12-25 due:2027-01-01 rec:+1m` produces an occurrence with `t:2027-01-25 due:2027-02-01`.

Each recurrence occurrence is a distinct record. If an occurrence has an ID, that ID must not be reused for another occurrence. An `after:` reference applies only to the record identified by that ID.

### Time estimates

```txt
2026-12-10 Call accountant @phone est:5m
2026-12-10 Review contract @computer est:30m
2026-12-10 Clean garage @home est:2h
```

Estimates use minutes (`m`) or hours (`h`) to help choose actions that fit the available time.

### Links and files

```txt
2026-12-10 Read documentation url:https://example.org/docs
2026-12-10 Prepare proposal file:files/ideas.txt file:files/proposal/brief.pdf
```

Multiple `url:` and `file:` fields are allowed on one record. Notes are ordinary files, not a separate metadata type. Metadata values contain no literal whitespace.

A `file:` path is relative to the collection's directory, the directory that holds the lists, and must point to a file inside it. Folders are separated with `/`, also on Windows. Absolute paths and paths that lead outside the collection, such as `../taxes.pdf`, are not valid `file:` values.

Keep linked files in a `files/` folder next to the lists. Subfolders such as `files/proposal/` can group related files. Links to files elsewhere in the collection are also valid.

## Optional checklists

Checklists are ordinary files. They support GTD practices such as the weekly review, so they have their own optional `checklists/` folder, next to `todo.txt` and `files/`. A checklist is not a GTD list and holds no records.

Create one `<name>.txt` file per checklist directly in `checklists/`, with one item per line. Blank lines between items can improve readability. To check an item, add a lowercase `x` followed by a space (`x `) at the beginning of the line. To uncheck it, remove that prefix. In a checklist, `x ` marks a checked item rather than a closed record, and the item stays in the checklist.

```txt
x Passport
x Phone charger
Toothbrush

Rain jacket
```

A checklist can stand alone, or a task or project can link to it with `file:`, like any other file:

```txt
2026-12-10 Pack for the trip +summer_trip file:checklists/packing.txt
```

Records that link to the same file share its checks. Completing the task or project is a separate step: checking every item does not complete the record, and completing the record does not change the checklist.

Unchecked templates can optionally be kept in `checklists/templates/`, the only subfolder of `checklists/`. To use a template, copy it to a new checklist and check items in the copy. For a trip to Athens, copy `checklists/templates/packing.txt` to `checklists/athens-packing.txt` and link the copy:

```txt
2026-12-10 Pack for Athens +athens_trip file:checklists/athens-packing.txt
```

The template stays unchecked for the next trip.

## Completion and cancellation

`done.txt` is a shared archive. Successful completion and cancellation are distinct outcomes.

```txt
x 2026-12-12 2026-12-10 Call the venue +new_years_eve @phone pri:A
x 2026-12-18 2026-12-10 Receive venue confirmation +new_years_eve who:Maria from:waitingfor
x 2027-01-01 2026-12-10 Host a memorable New Year's Eve party +new_years_eve from:projects
x 2026-12-11 2026-12-10 Buy spare decorations status:cancelled
```

- A closed record begins with lowercase `x` followed by a space.
- When archiving a new closure, record the completion or cancellation date immediately after `x`. Preserve an existing creation date immediately after it.
- When reading a closed record with one leading date, interpret it as the closure date and leave the creation date unspecified. With two leading dates, the first is the closure date and the second is the creation date. With no leading dates, both are unspecified.
- Preserve original priority using `pri:` when applicable.
- Without `from:`, archive provenance defaults to `todo.txt`.
- For any other source list, use `from:` followed by its filename without the `.txt` extension.
- Cancellation is explicit through `status:cancelled` and never satisfies a completion dependency.

Normally actions, completed project outcomes and resolved waiting items enter this archive. Moving a record between active lists, processing an inbox item, or activating a tickler is not completion. Reference material and horizons are not ordinarily archived as completed tasks.

## Recommended field order

The original todo.txt positional rules for priority and leading dates are retained. Project tags, contexts and metadata do not require fixed positions.

For consistent presentation, the recommended order for an open record is:

```txt
(priority) creation-date description +project @context id: parent: after: t: due: rec: est: who: h: url: file:
```

For a closed record:

```txt
x completion-date creation-date description +project @context metadata pri: status: from:
```

Only applicable fields are included. Unknown metadata may be retained without interpreting it.

## Compatibility and scope

GTD.txt extends the existing todo.txt record format rather than introducing a new task syntax. Legacy undated completed records remain readable.

Existing todo.txt files can generally be used directly. However, custom metadata keys that overlap with GTD.txt-defined fields may require review before use, as their interpretation may differ.

Traditional todo.txt tools can still interpret common fields. They may not understand the meaning of additional GTD.txt lists, blocking relationships, or cancellation metadata. Structural compatibility does not imply identical behavior in every tool.

Views, notifications, synchronization, and automation are outside the specification.

## Considerations for apps

Applications that read and write GTD.txt files face practical questions the format leaves open, such as preserving unknown fields, handling values with spaces, generating IDs across devices, and moving records safely between files. [CONSIDERATIONS.md](CONSIDERATIONS.md) collects recommended answers. It is guidance for implementers, not part of the format.

## Specification status

**Version 1.0 draft**

## License

The original GTD.txt specification is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Acknowledgements

Inspired by [todo.txt](https://github.com/todotxt/todo.txt), created by Gina Trapani and its contributors, and by David Allen's [Getting Things Done](https://gettingthingsdone.com/) methodology.

GTD and Getting Things Done are registered trademarks of the David Allen Company. GTD.txt is an independent format proposal and is not affiliated with or endorsed by the David Allen Company or the todo.txt project.
