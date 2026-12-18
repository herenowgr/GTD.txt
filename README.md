# GTD.txt

**Getting Things Done, in plain text.**

GTD.txt is an open format that keeps [todo.txt](https://github.com/todotxt/todo.txt) for actions and adds plain-text lists for projects, waiting items, and the rest of a GTD workflow. You can start with your existing `todo.txt` and add other lists as you need them.

You can keep, read, and edit your plain-text lists in any text editor, even if you switch apps. Maintaining a full collection by hand becomes impractical once you track dependencies, recurring actions, and links between lists. This guide shows how to work with the files yourself. To use the full format in practice, you need software that applies its rules across the collection.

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

**[Download the blank GTD.txt collection (ZIP)](templates/gtd-txt-collection.zip).** It includes all nine empty list files, the optional `contexts.txt` file, and the optional `files/`, `checklists/`, and `checklists/templates/` folders.

A calendar can be managed separately and requires no dedicated GTD.txt file. Use the optional `files/` folder for small attachments you want to keep with the collection, such as PDFs, text notes, and images. Use `path:` to link to a file or folder in its existing location (see [Links and files](#links-and-files)). Checklists go in an optional `checklists/` folder (see [Optional checklists](#optional-checklists)).

## The workflow

1. **Capture:** put new inputs in `inbox.txt`.
2. **Clarify:** decide what each input means and whether it requires action.
3. **Organize:** move it to the appropriate list, or discard it if unnecessary.
4. **Reflect:** regularly review actions, projects, waiting items, deferred ideas, and horizons.
5. **Engage:** choose an available action based on context, time, energy, and priority.

You can use an optional [checklist](#optional-checklists) to guide your weekly review.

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
| Context | `@phone` | Where you can do the task or what you need for it |
| Completion | `x` | Closed record marker at the beginning of a line |
| Metadata | `key:value` | Details such as a deadline or a link |

Creation dates are recommended for all records, but remain optional for compatibility with todo.txt. Dates use `YYYY-MM-DD`. Project and context names are case-sensitive, contain no whitespace, and may be chosen freely. A record can have multiple contexts.

## The lists in practice

### Inbox

`inbox.txt` is a capture point. Raw entries need no structure.

```txt
2026-12-10 Renew passport
2026-12-10 Idea for a podcast
2026-12-10 Ask about the electricity bill
```

### Actions

`todo.txt` holds actions and may include closed records from existing todo.txt files. An action can have at most one `+project` tag. A successfully completed action can satisfy a dependency before it is moved to `done.txt`.

```txt
(A) 2026-12-10 Call the venue +new_years_eve @phone due:2026-12-20 est:10m
2026-12-10 Buy decorations +new_years_eve @shopping
2026-12-10 Prepare playlist +new_years_eve @computer @lowenergy
```

Next Actions are the available open actions in this file. An action stays unavailable if its start date (`t:`) is in the future, invalid, or listed more than once. It also waits while any of its subtasks are open or any of its prerequisites are unmet. If a project is blocked by something it lists with `after:`, its actions are unavailable too.

### Contexts

Contexts describe the conditions under which an action can be done. Use tags such as `@home` for a place, `@phone` for a tool, or `@shopping` for a situation. When choosing a next action, use the contexts that fit your current situation.

```txt
2026-12-10 Call the electrician +home_renovation @phone
2026-12-10 Sort family photos @home @computer
```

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

In `projects.txt`, each entry describes a desired outcome and has exactly one project tag. A project is active while its record is open in `projects.txt`. The tag must be unique among active projects.

```txt
2026-12-10 Host a memorable New Year's Eve party +new_years_eve
2026-12-10 Plan a family reunion +family_reunion
```

A `+project` tag links to the active project with that exact tag, if one exists. Tags without a matching active project remain valid, including tags imported from todo.txt. Waiting items can belong to more than one project. A project needs an `id:` only if another record refers to it by ID.

A project may use `area:` to link to an `h:2` record in `horizons.txt` by ID. For example, write `area:h7` on the project record in `projects.txt` to link to the area with `id:h7`.

Keep project plans, notes, and possible future steps in support material. A project record can link to a file in the collection with `file:`, a file or folder in its existing location with `path:`, or a web page with `url:`. Here is a project with all three kinds of links in `projects.txt`.

```txt
2026-12-10 Move into the new apartment +move file:files/move-plan.txt path:D:/Documents/Move url:https://example.org/moving-guide
```

Put the next action you have decided to take in `todo.txt`, with the same project tag.

```txt
2026-12-10 Call a moving company for a quote +move @phone
```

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

On or after its `t:` date, move an open tickler back to `inbox.txt` to decide what to do with it.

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
2026-12-10 Maintain close family relationships id:h7 parent:h9 h:2
2026-12-10 Build financial independence h:3
2026-12-10 Live near enough for several generations of the family to share daily life id:h9 h:4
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

In this example, `parent:h9` links the area of focus “Maintain close family relationships” to the vision for living closer together. The link goes straight from level 2 to level 4. You can link to any higher level, including level 5. These links help you review how your horizons fit together and leave action availability unchanged.

## Metadata extensions

All fields are optional unless needed to express a particular record's meaning (for example, a tickler needs `t:` and a horizon statement needs `h:`).

| Key | Example | Meaning |
| --- | --- | --- |
| `id:` | `id:t12` | ID that stays unique across your lists |
| `parent:` | `parent:t12` | Parent action in `todo.txt` or higher horizon in `horizons.txt` |
| `after:` | `after:t1,t2` | Prerequisites that must all be completed |
| `t:` | `t:2026-12-15` | Start date for an action or reminder date for a tickler |
| `due:` | `due:2026-12-20` | Completion deadline |
| `rec:` | `rec:1w` | Recurrence interval for an action in `todo.txt` |
| `est:` | `est:30m` | Estimated duration |
| `who:` | `who:Maria_Papadopoulou` | Person or organization being waited on in `waitingfor.txt` |
| `h:` | `h:2` | Horizon number (2–5) in `horizons.txt` |
| `area:` | `area:h7` | Area of focus linked from a record in `projects.txt` |
| `url:` | `url:https://example.org` | External web link |
| `file:` | `file:files/plan.pdf` | File inside the collection |
| `path:` | `path:D:/Projects/Archive` | Absolute path to a file or folder |
| `status:` | `status:cancelled` | Cancelled rather than completed |
| `from:` | `from:projects` | Archive source other than todo.txt |

### IDs on demand

An identifier is necessary only when another record refers to it. IDs must be unique across the entire collection, remain stable when records move between lists, remain present in the archive, and never be recycled.

An ID has a lowercase prefix followed by one or more digits. Assign new IDs only in the lists below, using the prefix for the list where the ID is first assigned.

| List | Prefix | Example |
| --- | --- | --- |
| `todo.txt` | `t` | `t7` |
| `projects.txt` | `p` | `p3` |
| `waitingfor.txt` | `w` | `w7` |
| `horizons.txt` | `h` | `h9` |

Compare the full ID, so `t7` and `w7` are different IDs. A record keeps its ID when it moves to another list or into `done.txt`.

### Subtasks

In `todo.txt`, a subtask uses `parent:` to refer to its parent action by ID.

```txt
2026-12-10 Prepare presentation +conference id:t10
2026-12-10 Collect information +conference id:t11 parent:t10
2026-12-10 Create slides +conference id:t12 parent:t10 after:t11
2026-12-10 Rehearse presentation +conference parent:t10 after:t12
```

A child may itself be a parent. No indentation or fixed nesting depth is needed. An open subtask keeps its parent unavailable. Completing or cancelling the subtask resolves that blocker. A cancelled record does not satisfy an `after:` dependency. Resolving all subtasks leaves the parent open for manual completion.

### Dependencies

```txt
2026-12-10 Buy paint id:t21
2026-12-10 Paint bedroom id:t22 after:t21
2026-12-10 Move furniture back after:t22
```

Separate multiple prerequisite IDs with commas, as in `after:t21,t22`. The action waits until its prerequisites are completed. A cancelled prerequisite keeps the action blocked.

If the prerequisite's ID is valid and the record is confirmed missing from the collection, the reference no longer blocks the action. If the field itself has an error, such as the extra comma in `after:t21,,t22`, the action stays blocked until you fix it. When deleting a record, remove its ID from the `after:` fields that refer to it.

A prerequisite can use any valid record ID, including a project ID.

```txt
2026-12-10 Renovate kitchen +kitchen id:p30
2026-12-10 Host housewarming party +housewarming after:p30
```

A dependency can also point to a Waiting For item. In `waitingfor.txt`, record what you are waiting to receive.

```txt
2026-12-10 Receive the invoice id:w5
```

In `todo.txt`, link the action to the waiting item.

```txt
2026-12-10 Pay the supplier after:w5
```

Pay the supplier waits while `w5` is open. Completing `w5` satisfies the dependency even if the closed record is still in `waitingfor.txt`. Cancelling it keeps the action blocked.

### Circular blockers

A cycle happens when records are waiting on one another. To find a cycle, follow these relationships.

- A record waits for each open prerequisite in its `after:` field.
- A parent action waits for each open subtask.
- An action waits for its active project if that project is blocked by its own `after:` field.

Every record in a cycle is blocked. Other records follow the usual availability rules.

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

When adding months or years, keep the same day of the month. If that day does not exist in the target month, use the last day of that month. The next calculation starts from the date written. For example, `due:2027-01-31 rec:+1m` produces `due:2027-02-28`, and the occurrence after that is due on March 28.

Successfully completing an action in `todo.txt` with a valid `rec:` creates one next occurrence. Keep `rec:` on records in other lists without creating a next occurrence. Cancellation creates none. For strict recurrence, the previous scheduled date is `due:` if present, or `t:` otherwise. A strict recurrence without either field is invalid and does not generate an occurrence.

Write the calculated date to `due:` if the completed record had a deadline. Otherwise write it to `t:`, even if the completed record had neither field. When the completed record had both dates, shift `t:` by the same number of calendar days as `due:` to preserve the interval between them. Availability follows the usual rules. A new occurrence with a future `t:` stays unavailable until that date, while a deadline by itself does not delay availability.

For example, completing `Water plants rec:3d` on December 10 produces a new occurrence with `t:2026-12-13`. Completing `Renew permit t:2026-12-25 due:2027-01-01 rec:+1m` produces an occurrence with `t:2027-01-25 due:2027-02-01`.

Each recurrence occurrence is a distinct record. If an occurrence has an ID, that ID must not be reused for another occurrence. An `after:` reference applies only to the record identified by that ID.

The next occurrence keeps the action's description, priority, tags, and other metadata, including links, estimates, `parent:`, and `after:`. Its dates follow the rules above. The details of the closure stay with the closed record. A new open subtask still keeps its parent unavailable, even when the subtask has a future `t:`.

### Time estimates

```txt
2026-12-10 Call accountant @phone est:5m
2026-12-10 Review contract @computer est:30m
2026-12-10 Clean garage @home est:2h
```

Use a positive whole number of minutes (`m`) or hours (`h`). For an hour and a half, write `est:90m`.

### Links and files

```txt
2026-12-10 Read documentation url:https://example.org/docs
2026-12-10 Prepare proposal file:files/ideas.txt file:files/proposal/brief.pdf
2026-12-10 Review the project archive path:D:/Projects/Archive
```

A record can have multiple `url:`, `file:`, and `path:` fields. Notes are ordinary files.

A `file:` link points to a file inside your collection. Start the path from the folder that holds your lists, using `/` between folders, including on Windows.

Use `files/` for small attachments, such as PDFs, text notes, and images, that you want to keep with the collection. Subfolders such as `files/proposal/` can group related files. Links to files elsewhere in the collection, such as `file:checklists/packing.txt`, are also valid. The format sets no size limit.

Use `path:` to link to a file or folder in its existing location, for example a large file or a shared folder. The value must be an absolute path, such as `D:/Projects/Archive` or `/mnt/shared/Archive`. Use `/` as the folder separator. The record stores the path. On another device, the link opens only if that path is accessible there. If the path is unavailable, keep the value in the record. The link does not affect whether an action is available.

In `file:` and `path:` links, write a space as `%20` and a percent sign as `%25`. For example, link to `Quarterly Report.pdf` with `file:files/Quarterly%20Report.pdf`.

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
x (A) 2026-12-12 2026-12-10 Call the venue +new_years_eve @phone
x 2026-12-18 2026-12-10 Receive venue confirmation +new_years_eve who:Maria from:waitingfor
x 2027-01-01 2026-12-10 Host a memorable New Year's Eve party +new_years_eve from:projects
x 2026-12-11 2026-12-10 Buy spare decorations status:cancelled
```

- A closed record begins with lowercase `x` followed by a space.
- If the record had a priority, keep it immediately after `x `, before any dates.
- When archiving a new closure, write the completion or cancellation date after `x ` and any priority. Preserve an existing creation date immediately after the closure date.
- When reading a closed record with one leading date, interpret it as the closure date and leave the creation date unspecified. With two leading dates, the first is the closure date and the second is the creation date. With no leading dates, both are unspecified.
- Without `from:`, read the archived record as coming from `todo.txt`.
- For any other source list, use `from:` followed by its filename without the `.txt` extension.
- An unknown value or more than one `from:` field leaves the original list unknown. See the [archive source rules](GRAMMAR.md#archive-source).
- Cancellation is explicit through `status:cancelled` and never satisfies a completion dependency. When completing a record successfully, remove any `status:cancelled` fields from the archived line.

Normally actions, completed project outcomes and resolved waiting items enter this archive. Moving a record between active lists, processing an inbox item, or activating a tickler is not completion. Reference material and horizons are not ordinarily archived as completed tasks.

## Recommended field order

Priority and leading dates follow the positions shown below. Project tags, contexts and metadata do not require fixed positions.

For an open record, put the task description before the tags and fields.

```txt
(B) 2026-12-10 Update the budget +kitchen @computer due:2026-12-20 est:20m
```

Use the [metadata table](#metadata-extensions) as a guide when a record has several fields, and see [Completion and cancellation](#completion-and-cancellation) for closed records.

## Compatibility and scope

You can usually use an existing `todo.txt` as it is, including older entries that were completed without a date. If you already use custom fields, check whether any share a name with a [GTD.txt field](#metadata-extensions). An app that only supports todo.txt may show your actions without applying GTD.txt rules for dependencies or cancellation.

Views, notifications, synchronization, and automation are outside the specification.

## Considerations for apps

If you’re building a tool that reads or writes GTD.txt, see the [record grammar](GRAMMAR.md), [implementation guidance](CONSIDERATIONS.md), and [test cases](examples/parsing-cases.json). The [example collection](examples/README.md) shows how a full set of lists fits together.

## Specification status

**Version 1.0 draft**

Draft clarifications. The record grammar specifies how description tokens are joined in the parsed value and illustrates tag recognition with concrete input and output examples. A malformed ID in an applicable `parent:` or `area:` field leaves the link inactive, and the stored value is preserved.

## License

The original material in this repository is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). This includes the GTD.txt specification, record grammar, implementation guidance, templates, sample collection, and JSON test cases.

## Acknowledgements

Inspired by [todo.txt](https://github.com/todotxt/todo.txt), created by Gina Trapani and its contributors, and by David Allen's [Getting Things Done](https://gettingthingsdone.com/) methodology.

GTD and Getting Things Done are registered trademarks of the David Allen Company. GTD.txt is an independent format proposal and is not affiliated with or endorsed by the David Allen Company or the todo.txt project.
