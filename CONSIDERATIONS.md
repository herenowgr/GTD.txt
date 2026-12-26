# Considerations for apps

This implementation guidance applies to every app, script, or agent that writes to a GTD.txt collection, and to readers where relevant. [README.md](README.md) defines the format, and [GRAMMAR.md](GRAMMAR.md) defines how to read and write record tokens.

This guidance uses **MUST** for a requirement, **SHOULD** for a recommendation that can have exceptions, and **MAY** for an option, as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

<a id="preserving-what-you-do-not-understand"></a>

## Safe writes

- Writers MUST leave lines outside the requested change exactly as they found them. Within a changed record, preserve unknown fields, their values and positions, and the order of untouched words, tags and metadata. Keep malformed records and show the affected fields to the user. Preserve the existing encoding markers, line endings and blank lines as described in the [file and line rules](GRAMMAR.md#file-encoding-and-lines).
- Before replacing an existing file, writers MUST check whether it has changed since they read it, for example by comparing its modification time or WebDAV ETag. If it changed, reread it and apply the requested change to the current content.
- Writers MUST replace a file atomically where the platform supports it. For example, on a local filesystem, write the new content to a temporary file before replacing the original.
- For changes spanning two lists, see [Moving records between files](#moving-records-between-files).

[PlainDo Core](https://github.com/herenowgr/PlainDo-core) is an existing open-source TypeScript implementation that reads and writes GTD.txt.

## Files and lines

- Follow the [file encoding and line rules](GRAMMAR.md#file-encoding-and-lines) when reading or writing list files.
- Keep the order of records in a file unless the user explicitly sorts it.
- **Sorting by context.** Apps MAY group records by their `@context` tags and sort the groups alphabetically. A record with multiple contexts MAY appear once in each matching group. Each appearance refers to the same underlying record, so editing or completing it in one group is reflected in all groups.
- Treat `contexts.txt` as an optional helper file. It is not a tenth GTD list and holds no records. Use the first occurrence of each context and skip later occurrences of the same name when offering reusable contexts. Keep the duplicate lines as written.
- Treat the contents of `files/` and `checklists/` as ordinary files, not as GTD lists. They hold no records.

## Recognizing tokens

Follow the [token separators](GRAMMAR.md#token-separators), [record prefix](GRAMMAR.md#record-prefix), and [tag and metadata rules](GRAMMAR.md#tags-and-metadata). A tool MAY flag a line starting with lowercase `x` followed by a tab and ask the user whether the record is complete.

## Values that contain spaces

Use the grammar's [link encoding](GRAMMAR.md#link-values) for paths and its [underscore convention](GRAMMAR.md#underscores-in-metadata-values) for `who:`. Show the decoded name to the user and keep the original value when editing another field.

## Linked files

- Resolve a `file:` path from the collection's directory. Decode `%20` and any other percent-encoding first, then check the path: do not open a path that is absolute or leads outside the collection, for example through `..` or `%2E%2E`. Keep such a value unchanged in the line and show it as an invalid link.
- Write paths with `/` as the folder separator.
- Treat paths as case-sensitive. Write a `file:` path exactly as the file and folder names are spelled: Windows treats `Files/` and `files/` as the same folder, but WebDAV servers and Android usually do not.
- When importing a file into the collection, suggest `files/` as its folder, and let the user choose a subfolder of it. Suggest a whitespace-free filename, so that the path needs no `%20`.
- Apps that save voice recordings SHOULD keep them in `files/audio/` and link each one from its record with `file:`. A recording is an ordinary file, and the folder has no special meaning.
- Resolve `path:` on the device opening the link. Open it when the user selects it. If the platform cannot use the path or the target is missing, show the link as unavailable and preserve its value.

## Checklists

- In a file in `checklists/`, each line is one item, in file order. Ignore blank lines and lines that contain only spaces or tabs, and keep them when rewriting the file.
- The prefix `x ` has a different meaning in a checklist. In the nine lists defined in [The files](README.md#the-files), it marks a closed record and the usual archiving rules apply. In a file in `checklists/`, it marks a checked item. A checked item stays in its checklist: do not archive it, move it to `done.txt`, or add a date to it.
- When the user checks or unchecks an item, change only the prefix: add `x ` at the beginning of the line, or remove it. Leave the rest of the line, every other line, and the line endings unchanged.
- Treat `+project`, `@context`, dates and `key:value` fields in a checklist item as plain text.
- Open a linked checklist with the usual `file:` rules. An app MAY show a linked file in `checklists/` in its own checklist view instead of passing it to another app.
- If a record links to a checklist that does not exist, show the link as missing and offer to create the checklist, for example from a template. Keep the link in the line until the user changes it.
- Several records and devices can change the same checklist. Follow the [safe write rules](#safe-writes) so that a check made on one device is carried forward.
- Checklists are the `.txt` files directly in `checklists/`, and templates are the `.txt` files in `checklists/templates/`. Files in `checklists/templates/` are templates, not checklists in use. Apps SHOULD show them apart from the other checklists, and SHOULD NOT look for checklists in other subfolders.
- When the user creates a checklist from a template, first copy the template to an unused path in `checklists/`, writing only if that path does not exist yet. Remove any `x ` prefixes in the copy. If the user asked to link the new checklist to a task or project, add the `file:` link only after the copy has succeeded.
- A recurring record keeps its `file:` links in the next occurrence, so every occurrence shares the same checklist and its checks. An app MAY offer to uncheck all items, or to link the next occurrence to a new copy of a template.

## Repeated and unexpected fields

Follow the [grammar for repeated fields](GRAMMAR.md#repeated-fields). Preserve the values and their order when editing another part of the record.

| Field | Case | Handling |
| --- | --- | --- |
| `url:`, `file:`, `path:` | Repeated | Each occurrence supplies a separate link. |
| Other single-value fields | Repeated | Read the first occurrence wherever no field-specific rule applies. A tool MAY warn about repeats. |
| `after:` | Repeated | Evaluate the references in every occurrence. A tool MAY suggest combining the IDs in one field. |
| `after:` | Malformed | Follow [prerequisite validation](GRAMMAR.md#prerequisites). Report the error and keep the record unavailable until the field is corrected. |
| `parent:`, `area:`, `h:` | Repeated where applicable | Leave the relationship inactive or the level unrecognized. A tool MAY warn. See [relationship rules](GRAMMAR.md#record-ids-and-relationships). |
| `parent:`, `area:` | Invalid ID or unresolved horizon target | Keep the link inactive. Report an invalid ID as described in the [relationship rules](GRAMMAR.md#record-ids-and-relationships). |
| `h:` | Invalid in `horizons.txt` | Leave the level unrecognized. The record cannot be the target of an `area:` or horizon `parent:` link. A tool MAY warn. Outside `horizons.txt`, follow the [token rules](GRAMMAR.md#tags-and-metadata). |
| `id:` | Repeated on one record or used on multiple records | Follow the [ID rules](GRAMMAR.md#record-ids-and-relationships). Leave the ambiguity for the user to resolve. A tool SHOULD show the reason until the IDs are corrected. |
| `status:` | Repeated or unexpected | Use the [cancellation rules](GRAMMAR.md#cancellation-status) and report repeated fields. |
| `from:` | Repeated or unrecognized in `done.txt` | Report the source as unknown. Restoration to the original list requires a known source. See [archive source](GRAMMAR.md#archive-source). |
| Leading date | Invalid calendar date | Preserve its position and leave the date unspecified. A tool MUST tell the user the date does not exist. See [record prefix](GRAMMAR.md#record-prefix). |
| `t:` | Repeated or invalid | Follow the [start date rules](GRAMMAR.md#start-dates-and-deadlines) and report the field as written. A tool MAY offer to keep one value and remove the others. |
| `due:` | Repeated or invalid | Follow the [deadline rules](GRAMMAR.md#start-dates-and-deadlines) and report the field. |
| `t:` and `due:` | Both valid, with the deadline before the start date | Apply both dates under their [usual rules](GRAMMAR.md#start-dates-and-deadlines). A tool MAY warn. |
| `rec:`, `t:`, `due:` | Invalid recurrence rule, or a repeated or invalid recurrence date | Follow [recurrence validation](GRAMMAR.md#recurrence-intervals). Successful completion still closes the record. |
| `rec:` | Repeated on an action being completed | A tool MUST ask the user to select a recurrence or close without repeating. Preserve all values until the user decides. Write only the selected value to a new occurrence. |
| `est:` | Invalid | Keep the stored value and leave the estimate unspecified. An editor MAY convert fractional hours on input as described in the [estimate rules](GRAMMAR.md#time-estimates). |

## Identifiers and multiple devices

The [ID rules](README.md#ids-on-demand) apply across the collection. Sequential IDs (`id:t12`, `id:t13`) can collide when two devices create records while offline and later sync.

- Apps that sync SHOULD choose numeric parts that are unlikely to collide, for example by generating a sufficiently long random number after the list prefix.
- Before assigning a new ID, check all nine lists for IDs and references. Do not assign an ID that a record still refers to, even if the target is missing.
- Never remove an ID from a record that another record refers to.

## Moving records between files

Moving a record between lists requires writing two files. Each write follows the [safe write rules](#safe-writes).

- Writers MUST write the destination first and remove the source record only after the destination write succeeds. A failure to remove the source can leave a recoverable duplicate.
- If the same record appears in two lists after a sync, and both copies have the same `id:`, a tool MAY offer to remove one of them.

## Recurrence details

- When an app records a completion date automatically, use the device's current local date.
- Give the new occurrence the completion date as its creation date.
- The new occurrence MUST have a fresh `id:` or omit the field. Assign a new ID when something needs to refer to the occurrence.
- A strict recurrence whose scheduled date is far in the past still creates a single next occurrence, which can itself be overdue. A tool MAY offer to skip forward to the next future date.
- Follow the [recurrence grammar](GRAMMAR.md#recurrence-intervals) when handling an unsupported unit. Keep the field for the user to correct.

## Records at the edges of the lists

- **Actions with more than one project tag.** Keep the line as written and leave its project membership unresolved. Apply the other availability rules as usual. Apps SHOULD warn the user and let them choose one tag or remove them all. Before creating the next occurrence of a recurring action, apps MUST ask the user to make that choice if the tags are still unresolved.
- **Active projects with the same tag.** Leave project membership unresolved for actions with that tag. Apply the other availability rules as usual. Apps SHOULD warn that the tag matches more than one active project.
- **Projects that leave `projects.txt`.** When a project is completed, cancelled or moved to `somedaymaybe.txt`, its `+tag` no longer matches an active project. Its open actions stay valid and available under the usual rules. An app SHOULD point them out during review. When deferring a project, an app MAY also show its open actions so the user can choose which ones to defer.
- **Closed records outside `todo.txt` and `done.txt`.** A line starting with `x ` in another list is still a closed record. If it was completed successfully and has a unique ID, it satisfies dependencies before it is archived. Apps SHOULD show it as closed and MAY offer to archive it to `done.txt` with the matching `from:`.
- **Missing or closed parent actions.** A subtask's `parent:` does not block the subtask when the parent is missing or closed. Apply the usual availability rules, including any separate `after:` dependency. If the parent is missing, apps MAY tell the user.
- **Ticklers returning to the inbox.** A tickler without `t:` stays in `ticklers.txt` until it has a valid start date. Apps MAY show a warning. When a tickler activates and moves to `inbox.txt`, remove its `t:`. Keep its `id:` and creation date.
- **Confirmed missing prerequisites.** A well-formed `after:` reference to an ID confirmed missing from the collection leaves the dependent record subject to its other availability rules. This can happen when the user removes a record from `done.txt` in a text editor. Tools SHOULD show a warning and MAY offer to remove the reference. Preserve it until the user requests removal. A [malformed field](GRAMMAR.md#prerequisites) requires a correction.
- **Deleting a prerequisite through a tool.** Remove only the deleted record's ID from the referring `after:` fields. Preserve the other IDs and remove the field if it would otherwise be empty. A tool SHOULD show how many records will change before the user confirms.
- **Cancelled prerequisites.** A cancelled prerequisite keeps the dependent record blocked until the user removes the dependency. Apps SHOULD show this reason, and SHOULD say how many open records depend on a record before the user cancels it.
- **Duplicate IDs.** If more than one record has the same ID, including records in `done.txt`, the ID is ambiguous. Keep every open record with that ID unavailable, and keep records that refer to it blocked. Show the reason until only one record has the ID.
- **Lists that could not be read.** A list that could not be read, for example during a failed sync, does not show that a prerequisite is missing. Use the last confirmed content of that list and tell the user. If there is no confirmed content, treat the dependency as unconfirmed and keep the dependent record blocked.

## Compatibility with other todo.txt tools

- Other tools sometimes archive completed tasks to their own `done.txt` without `from:` or a priority. Read such records normally.
- Look for completed prerequisites in `todo.txt` and `done.txt` because other tools can move them into the archive at any time.
- Other tools sometimes write a completion date without a creation date, or no dates at all. Read these records using the [record prefix rules](GRAMMAR.md#record-prefix).
