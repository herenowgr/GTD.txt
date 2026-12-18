# Considerations for apps

This document collects practical guidance for applications that read and write GTD.txt files. It is **not** part of the format itself: [README.md](README.md) remains the specification. The points below describe how an app can stay safe and predictable when other tools, other devices, or the user's own text editor touch the same files.

The key words "MUST", "SHOULD" and "MAY" are used as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), and apply to this guidance only.

## Files and lines

- Read and write files as UTF-8. Ignore a leading byte order mark when parsing. Preserve it when editing an existing file and write new files without one.
- Accept both LF and CRLF line endings. When rewriting an existing file, keep the line ending it already uses.
- Ignore blank lines and lines that contain only whitespace. Do not treat them as records.
- Keep the order of records in a file unless the user explicitly sorts it.
- **Sorting by context.** Apps MAY group records by their `@context` tags and sort the groups alphabetically. A record with multiple contexts MAY appear once in each matching group. Each appearance refers to the same underlying record, so editing or completing it in one group is reflected in all groups.
- Treat `contexts.txt` as an optional helper file. It is not a tenth GTD list and holds no records. Use the first occurrence of each context and skip later occurrences of the same name when offering reusable contexts. Keep the duplicate lines as written.
- Treat the contents of `files/` and `checklists/` as ordinary files, not as GTD lists. They hold no records.

## Preserving what you do not understand

Users edit these files by hand and with other tools. An app SHOULD leave every line exactly as it found it unless the user changed that record.

- Keep unknown `key:value` fields, and their position in the line, when editing a record.
- Keep words, tags and metadata in their original order. Do not reorder a record into the recommended field order just because it was loaded or displayed.
- Do not rewrite lines the user did not change. Rewriting a whole file to normalize formatting creates sync conflicts and hides real changes.
- Keep records that look malformed (for example an invalid date) instead of dropping them. Show them to the user as they are.

## Recognizing tokens

Use the [record grammar](GRAMMAR.md) to classify tokens consistently.

- An initial lowercase `x` followed by a tab leaves the record open. Apps MAY flag the unclear completion marker and ask the user whether the task is complete.
- Split a record using the [token separators](GRAMMAR.md#token-separators).
- `+project` and `@context` are recognized only at the start of a token, and only when followed by at least one non-whitespace character. An email address such as `name@example.org` is not a context.
- A token that starts with `http://` or `https://` is description text. To record it as a link field, write `url:https://…`.
- Otherwise, a token is metadata when it has the form `key:value`, where the key starts with an ASCII letter and contains only ASCII letters, ASCII digits, `_` or `-`. The first colon separates key and value. The value must be nonempty except for the exact token `after:`, which is recognized with an empty value and fails prerequisite validation. A time such as `10:30` is description text because it starts with a digit.

## Values that contain spaces

Metadata values contain no literal whitespace. Apps need a consistent way to handle names and paths that do.

- For `file:` and `path:`, follow the specification's percent-encoding rules.
- For `url:`, preserve existing percent escapes when saving and pass the stored URL to the link opener as written.
- For `who:`, write spaces as `_` (for example `who:Maria_Papadopoulou`) and show them as spaces in the interface. In unknown metadata values, keep `_` literal.

## Linked files

- Resolve a `file:` path from the collection's directory. Decode `%20` and any other percent-encoding first, then check the path: do not open a path that is absolute or leads outside the collection, for example through `..` or `%2E%2E`. Keep such a value unchanged in the line and show it as an invalid link.
- Write paths with `/` as the folder separator.
- Treat paths as case-sensitive. Write a `file:` path exactly as the file and folder names are spelled: Windows treats `Files/` and `files/` as the same folder, but WebDAV servers and Android usually do not.
- When importing a file into the collection, suggest `files/` as its folder, and let the user choose a subfolder of it. Suggest a whitespace-free filename, so that the path needs no `%20`.
- Resolve `path:` on the device opening the link. Open it when the user selects it. If the platform cannot use the path or the target is missing, show the link as unavailable and preserve its value.

## Checklists

- In a file in `checklists/`, each line is one item, in file order. Ignore blank lines and lines that contain only spaces or tabs, and keep them when rewriting the file.
- The prefix `x ` has a different meaning in a checklist. In the nine lists defined in [The files](README.md#the-files), it marks a closed record and the usual archiving rules apply. In a file in `checklists/`, it marks a checked item. A checked item stays in its checklist: do not archive it, move it to `done.txt`, or add a date to it.
- When the user checks or unchecks an item, change only the prefix: add `x ` at the beginning of the line, or remove it. Leave the rest of the line, every other line, and the line endings unchanged.
- Treat `+project`, `@context`, dates and `key:value` fields in a checklist item as plain text.
- Open a linked checklist with the usual `file:` rules. An app MAY show a linked file in `checklists/` in its own checklist view instead of passing it to another app.
- If a record links to a checklist that does not exist, show the link as missing and offer to create the checklist, for example from a template. Keep the link in the line until the user changes it.
- Several records and several devices can change the same checklist. Before writing it, check whether it changed since it was read, as for the lists (see [Moving records between files](#moving-records-between-files)), so that a check made on one device is not undone by another.
- Checklists are the `.txt` files directly in `checklists/`, and templates are the `.txt` files in `checklists/templates/`. Files in `checklists/templates/` are templates, not checklists in use. Apps SHOULD show them apart from the other checklists, and SHOULD NOT look for checklists in other subfolders.
- When the user creates a checklist from a template, first copy the template to an unused path in `checklists/`, writing only if that path does not exist yet. Remove any `x ` prefixes in the copy. If the user asked to link the new checklist to a task or project, add the `file:` link only after the copy has succeeded.
- A recurring record keeps its `file:` links in the next occurrence, so every occurrence shares the same checklist and its checks. An app MAY offer to uncheck all items, or to link the next occurrence to a new copy of a template.

## Repeated and unexpected fields

- `url:`, `file:`, and `path:` may appear more than once. For single-value fields, use the first occurrence and keep the rest unchanged in the line unless a rule below says otherwise. An app MAY warn the user about the duplicate.
- **Repeated dependencies.** If `after:` appears more than once, use the prerequisites from all occurrences and keep the line as written. Apps MAY warn the user and suggest combining the IDs in one comma-separated field.
- **Malformed dependencies.** If an `after:` field is empty, contains an empty list element, or contains an ID with invalid syntax, keep the line as written, report the error, and keep the record unavailable until the field is corrected.
- **Repeated relationships or horizon levels.** If `parent:`, `area:`, or `h:` appears more than once where it applies, keep all values as written. Leave the relationship inactive or the horizon level unrecognized. Apps MAY show a warning.
- **IDs.** If a record has more than one `id:`, it is unavailable, and records that refer to any of its IDs stay blocked. Do not choose one of the IDs automatically. Apps SHOULD show the reason until only one `id:` is left.
- `status:` applies only to closed records. Keep it as written on an open record. On a closed record, any `status:cancelled` makes the outcome cancelled. Otherwise the outcome is completed. Preserve undefined and repeated values when reading or editing unrelated fields, and report a warning when `status:` is repeated.
- Treat dates that do not exist on the calendar (for example `2027-02-30`) as invalid. Keep them in the line.
- **Invalid leading dates.** If a date in a leading date position does not exist on the calendar, leave that date unspecified. Apps MUST tell the user that the date as written does not exist.
- **Start dates.** If `t:` appears more than once, or a `t:` is invalid, the record is unavailable and a tickler does not activate until the user fixes the field. Do not choose one of the dates automatically. Apps SHOULD show the reason with the values as written, and MAY offer to keep one value and remove the others.
- **Due dates.** If `due:` appears more than once, or a `due:` is invalid, the record is not overdue and its availability does not change. Apps SHOULD show a warning.
- **Deadline before start date.** If both dates are valid and `due:` is earlier than `t:`, keep both and apply their usual rules. Apps MAY warn that the deadline falls before the start date.
- **Recurrence dates.** A recurring record with more than one `t:` or `due:`, or with an invalid one, does not generate an occurrence. Completion still closes the record.
- **Repeated recurrence fields.** When completing an action with more than one `rec:`, apps MUST ask the user which value to use or whether to close the action without creating a next occurrence. Keep all values as written until the user decides. If the user chooses a recurrence, write only the chosen `rec:` value in the next occurrence.
- **Estimates.** Keep an invalid `est:` value as written and treat the record as having no estimate. An editor MAY accept fractional hours as input and save the equivalent in minutes when it is a positive whole number, for example `1.5h` as `est:90m`.
- `h:` is meaningful only in `horizons.txt`. In other lists, treat it as description text. Keep an invalid `h:` value in `horizons.txt`. The record has no recognized level and cannot be the target of an `area:` or horizon `parent:` link. Apps MAY show a warning.
- **Unresolved horizon links.** Keep `area:` and horizon `parent:` values as written when the target is missing, ambiguous, or at an ineligible level. Leave the link inactive.

## Identifiers and multiple devices

IDs must be unique across the whole collection and must never be reused. Sequential IDs (`id:t12`, `id:t13`) are easy to read but can collide when two devices create records while offline and later sync.

- Apps that sync SHOULD choose numeric parts that are unlikely to collide, for example by generating a sufficiently long random number after the list prefix.
- Before assigning a new ID, check all nine lists for IDs and references. Do not assign an ID that a record still refers to, even if the target is missing.
- Never remove an ID from a record that another record refers to.

## Moving records between files

Moving a record from one list to another means writing two files. If the app stops between the two writes, or the sync service sees only one of them, the record can be lost or duplicated.

- Write the destination file first, then remove the record from the source file. A duplicate is easier to notice and fix than a lost record.
- If the same record appears in two lists after a sync, and both copies have the same `id:`, an app MAY offer to remove one of them.
- Rewrite files atomically where the platform allows it: write to a temporary file, then replace the original.
- Before writing, check whether the file changed since it was read (for example by comparing its modification time or WebDAV ETag). If it did, read it again and apply the change to the new content instead of overwriting.

## Recurrence details

- When an app records a completion date automatically, use the device's current local date.
- Give the new occurrence the completion date as its creation date.
- The new occurrence MUST NOT keep the completed record's `id:`. Omit it, or assign a new ID if something needs to refer to the new occurrence.
- A strict recurrence whose scheduled date is far in the past still creates a single next occurrence, which may itself be overdue. Apps MAY offer to skip forward to the next future date.
- Units other than `d`, `w`, `m` and `y` (for example `b` for business days in some tools) are not defined. Keep the field and do not generate an occurrence from it.

## Records at the edges of the lists

- **Actions with more than one project tag.** Keep the line as written and leave its project membership unresolved. Apply the other availability rules as usual. Apps SHOULD warn the user and let them choose one tag or remove them all. Before creating the next occurrence of a recurring action, apps MUST ask the user to make that choice if the tags are still unresolved.
- **Active projects with the same tag.** Leave project membership unresolved for actions with that tag. Apply the other availability rules as usual. Apps SHOULD warn that the tag matches more than one active project.
- **Projects that leave `projects.txt`.** When a project is completed, cancelled or moved to `somedaymaybe.txt`, its `+tag` no longer matches an active project. Its open actions stay valid and available under the usual rules. An app SHOULD point them out during review. When deferring a project, an app MAY also show its open actions so the user can choose which ones to defer.
- **Closed records outside `todo.txt` and `done.txt`.** A line starting with `x ` in another list is still a closed record. If it was completed successfully and has a unique ID, it satisfies dependencies before it is archived. Apps SHOULD show it as closed and MAY offer to archive it to `done.txt` with the matching `from:`.
- **Missing or closed parent actions.** A subtask's `parent:` does not block the subtask when the parent is missing or closed. Apply the usual availability rules, including any separate `after:` dependency. If the parent is missing, apps MAY tell the user.
- **Ticklers returning to the inbox.** A tickler without `t:` stays in `ticklers.txt` until it has a valid start date. Apps MAY show a warning. When a tickler activates and moves to `inbox.txt`, remove its `t:`. Keep its `id:` and creation date.
- **Missing prerequisites.** A well-formed `after:` reference to an ID that no record has no longer blocks the dependent record. This happens, for example, when the user removes records from `done.txt` or deletes a record with another tool. Apps SHOULD show a warning on the dependent record and MAY offer to remove the reference. Keep the reference in the line until the user removes it.
- **Deleted prerequisites.** When deleting a record, remove only its ID from the `after:` fields that reference it, and keep the other IDs. Apps SHOULD say how many records will change before the user confirms.
- **Cancelled prerequisites.** A cancelled prerequisite keeps the dependent record blocked until the user removes the dependency. Apps SHOULD show this reason, and SHOULD say how many open records depend on a record before the user cancels it.
- **Duplicate IDs.** If more than one record has the same ID, including records in `done.txt`, the ID is ambiguous. Keep every open record with that ID unavailable, and keep records that refer to it blocked. Show the reason until only one record has the ID.
- **Lists that could not be read.** A list that could not be read, for example during a failed sync, does not show that a prerequisite is missing. Use the last confirmed content of that list and tell the user. If there is no confirmed content, treat the dependency as unconfirmed and keep the dependent record blocked.

## Compatibility with other todo.txt tools

- Other tools may archive completed tasks to their own `done.txt` without `from:` or a priority. Read such records normally.
- **Unknown archive source.** Keep a record with an [unknown source](GRAMMAR.md#archive-source) in `done.txt` and show that its original list is unknown. Restoring to the original list requires a known source.
- Other tools may move completed records out of `todo.txt` at any time. Do not rely on a completed prerequisite staying in `todo.txt`; also look in `done.txt`.
- Other tools may write a completion date without a creation date, or no dates at all. The specification already defines how to read these lines.
