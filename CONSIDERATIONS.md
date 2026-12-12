# Considerations for apps

This document collects practical guidance for applications that read and write GTD.txt files. It is **not** part of the format itself: [README.md](README.md) remains the specification. The points below describe how an app can stay safe and predictable when other tools, other devices, or the user's own text editor touch the same files.

The key words "MUST", "SHOULD" and "MAY" are used as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), and apply to this guidance only.

## Files and lines

- Read and write files as UTF-8. Ignore a leading byte order mark when reading, and do not add one when writing.
- Accept both LF and CRLF line endings. When rewriting an existing file, keep the line ending it already uses.
- Ignore blank lines and lines that contain only whitespace. Do not treat them as records.
- Keep the order of records in a file unless the user explicitly sorts it.
- Treat `contexts.txt` as an optional helper file. It is not a tenth GTD list and holds no records.
- Treat the contents of `files/` and `checklists/` as ordinary files, not as GTD lists. They hold no records.

## Preserving what you do not understand

Users edit these files by hand and with other tools. An app SHOULD leave every line exactly as it found it unless the user changed that record.

- Keep unknown `key:value` fields, and their position in the line, when editing a record.
- Keep words, tags and metadata in their original order. Do not reorder a record into the recommended field order just because it was loaded or displayed.
- Do not rewrite lines the user did not change. Rewriting a whole file to normalize formatting creates sync conflicts and hides real changes.
- Keep records that look malformed (for example an invalid date) instead of dropping them. Show them to the user as they are.

## Recognizing tokens

The specification does not define a formal grammar, so apps can interpret the same line differently. The following rules match the common todo.txt practice:

- A record is split into tokens on whitespace.
- `+project` and `@context` are recognized only at the start of a token, and only when followed by at least one non-whitespace character. An email address such as `name@example.org` is not a context.
- A token is metadata only when it has the form `key:value`, where the key starts with a letter and contains only letters, digits, `_` or `-`, and the value is not empty. The first colon separates key and value.
- Under these rules a time such as `10:30` is not metadata, because its key starts with a digit. A bare link such as `https://example.org` in the description is a known edge case: it would be read as the key `https`. Apps SHOULD treat `http` and `https` keys as description text, and users SHOULD write links as `url:https://…`.

## Values that contain spaces

Metadata values contain no literal whitespace. Apps need a consistent way to handle names and paths that do.

- For `file:` and `url:`, encode spaces as `%20` when writing and decode them when opening the link or file. Windows paths in particular often contain spaces.
- For `who:` and other text values, a common convention is to write spaces as `_` (for example `who:Maria_Papadopoulou`) and show them as spaces in the interface.

## Linked files

- Resolve a `file:` path from the collection's directory. Decode `%20` and any other percent-encoding first, then check the path: do not open a path that is absolute or leads outside the collection, for example through `..` or `%2E%2E`. Keep such a value unchanged in the line and show it as an invalid link.
- Write paths with `/` as the folder separator.
- Treat paths as case-sensitive. Write a `file:` path exactly as the file and folder names are spelled: Windows treats `Files/` and `files/` as the same folder, but WebDAV servers and Android usually do not.
- When importing a file into the collection, suggest `files/` as its folder, and let the user choose a subfolder of it. Suggest a whitespace-free filename, so that the path needs no `%20`.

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

- `url:` and `file:` may appear more than once. For other defined keys that hold a single value, such as `due:`, `t:`, `rec:` or `id:`, use the first occurrence and keep the rest unchanged in the line. An app MAY warn the user about the duplicate.
- A `status:` value other than `cancelled` is not defined. Treat such a closed record as completed and keep the value as it is.
- Treat dates that do not exist on the calendar (for example `2027-02-30`) as invalid. Ignore the field for scheduling and keep it in the line.
- `h:` is meaningful only in `horizons.txt`. Some todo.txt tools use `h:1` to mean "hidden", so do not interpret `h:` in other lists.

## Identifiers and multiple devices

IDs must be unique across the whole collection and must never be reused. Sequential numbers (`id:12`, `id:13`) are easy to read but can collide when two devices create records while offline and later sync.

- Apps that sync SHOULD generate IDs that are unlikely to collide, such as short random strings (for example `id:k7f3q`), or numbers combined with a device prefix.
- Before assigning a new ID, check the active lists and `done.txt` for existing use, including the archive.
- Never remove an ID from a record that another record refers to.

## Moving records between files

Moving a record from one list to another means writing two files. If the app stops between the two writes, or the sync service sees only one of them, the record can be lost or duplicated.

- Write the destination file first, then remove the record from the source file. A duplicate is easier to notice and fix than a lost record.
- If the same record appears in two lists after a sync, and both copies have the same `id:`, an app MAY offer to remove one of them.
- Rewrite files atomically where the platform allows it: write to a temporary file, then replace the original.
- Before writing, check whether the file changed since it was read (for example by comparing its modification time or WebDAV ETag). If it did, read it again and apply the change to the new content instead of overwriting.

## Recurrence details

- When adding months or years to a date that does not exist in the target month (for example January 31 plus `1m`), use the last day of that month (February 28 or 29).
- Give the new occurrence the completion date as its creation date.
- The new occurrence MUST NOT keep the completed record's `id:`. Omit it, or assign a new ID if something needs to refer to the new occurrence.
- A strict recurrence whose scheduled date is far in the past still creates a single next occurrence, which may itself be overdue. Apps MAY offer to skip forward to the next future date.
- Units other than `d`, `w`, `m` and `y` (for example `b` for business days in some tools) are not defined. Keep the field and do not generate an occurrence from it.

## Records at the edges of the lists

- **Projects that leave `projects.txt`.** When a project is completed, cancelled or moved to `somedaymaybe.txt`, its `+tag` no longer matches an active project. Its open actions stay valid and available under the usual rules. An app SHOULD point them out during review so the user can decide what to do with them.
- **Closed records outside `todo.txt` and `done.txt`.** A line starting with `x ` in another list is still a closed record. Apps SHOULD show it as closed and MAY offer to archive it to `done.txt` with the matching `from:`.
- **Ticklers returning to the inbox.** When a tickler moves to `inbox.txt`, keep or remove its `t:` consistently. Removing it avoids an old date following the item into `todo.txt`. Keep `id:` and the creation date in either case.
- **Missing prerequisites.** A missing `after:` target keeps the dependent record blocked. If the user removes records from `done.txt`, dependent records can stay blocked forever. Apps SHOULD show the reason a record is unavailable, including a missing prerequisite.

## Compatibility with other todo.txt tools

- Other tools may archive completed tasks to their own `done.txt` without `from:` or `pri:`. Read such records normally.
- Other tools may move completed records out of `todo.txt` at any time. Do not rely on a completed prerequisite staying in `todo.txt`; also look in `done.txt`.
- Other tools may write a completion date without a creation date, or no dates at all. The specification already defines how to read these lines.
