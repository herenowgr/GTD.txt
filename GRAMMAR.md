# GTD.txt record grammar

This document defines how to read and write GTD.txt record tokens. See the [GTD.txt specification](README.md) for record semantics and collection rules.

## File encoding and lines

Read and write list files as UTF-8. Ignore an initial UTF-8 byte order mark (BOM) when parsing. When editing an existing file, preserve its BOM if present. Write new files without a BOM.

Accept LF (`U+000A`) and CRLF (`U+000D U+000A`) line endings. Readers also accept lone CR (`U+000D`) line endings in existing files. Preserve the existing line endings and keep empty or whitespace-only lines in place when editing. Empty or whitespace-only lines produce no records. A final line can contain a record even when it has no line ending.

## Token separators

Split the file into records before splitting each record into tokens. Within a record, the following code points separate tokens:

- `U+0009`, `U+000B`, `U+000C`, and `U+0020` (tab, vertical tab, form feed, and space).
- `U+00A0`, `U+1680`, `U+2000` through `U+200A`, `U+2028`, `U+2029`, `U+202F`, `U+205F`, `U+3000`, and `U+FEFF`.

This list includes no-break spaces and other spacing characters that can be introduced by pasted text. For example, `Call` followed by `U+00A0` and `@phone` has the description `Call` and the context `phone`. When writing new tokens, use an ordinary space (`U+0020`).

## Record prefix

A record is closed when the line begins with lowercase `x` followed by an ordinary space (`U+0020`). An uppercase `X`, a leading indent before `x`, or `x` followed by a tab or a no-break space leaves the record open.

Read an optional priority token from `(A)` through `(Z)` before any leading dates. In a closed record it follows the `x ` marker. In an open record it is the first token. A priority-shaped token after a date or description remains description text.

An open record may have one leading date, the creation date. A closed record may have two leading dates. The first is the closure date and the second is the creation date. A closed record with one leading date has a closure date only.

Leading date tokens must have the shape `YYYY-MM-DD` with ASCII digits. If a token in a leading date position has this shape but is not a valid calendar date, preserve it, report the invalid date, and leave that date unspecified. The token still occupies its date position. For example, `x 2027-02-30 2027-02-10 Call the venue` has an unspecified closure date and a creation date of `2027-02-10`.

## Tags and metadata

After reading the record prefix, classify each remaining whitespace-delimited token in the following order. These rules apply to records in the GTD.txt lists. Checklists and `contexts.txt` have their own rules.

1. A token beginning with `+` followed by at least one character is a project tag unless the remainder consists only of digits `0` through `9`. A plus sign followed only by those digits stays in the description, as in `Call +30 210 1234567`. A token beginning with `@` followed by at least one character is a context tag. The entire remainder of a tag token is the name, including any punctuation. Tag names are case-sensitive and may contain Unicode characters.
2. A token beginning with `http://` or `https://`, in any letter case, is description text. Use `url:` to store a web link as metadata.
3. A token is metadata if it has the form `key:value`. The key must match `[A-Za-z][A-Za-z0-9_-]*` in full. The first colon separates the key and value. The value must contain at least one character and may contain Unicode characters and further colons. The exact token `after:` is also recognized as metadata, with an empty value that fails prerequisite validation. Keys are case-sensitive. Only the exact spelling of a defined key carries its defined meaning. In a list other than `horizons.txt`, an `h:` token is description text.
4. Every other token is description text.

Token recognition and field validation are separate steps. `due:tomorrow` is a metadata token with an invalid date value. Keep the token as written and apply the field's invalid-value rule. Keep unknown fields and their position when editing a record. Preserve lines outside the requested edit exactly as written.

To derive the parsed description, keep the description tokens in their original order and join them with one ordinary space (`U+0020`) between adjacent tokens. The result has no leading or trailing separator. If there are no description tokens, the parsed description is empty. This rule applies to the parsed value. Preserve the separators in a stored line outside the requested edit.

### Examples

| Token | Result |
| --- | --- |
| `+café-renovation` | Project tag named `café-renovation`. |
| `+2027Plan` | Project tag named `2027Plan`. |
| `+30`, `+302101234567` | Description text. |
| `@café.` | Context tag named `café.`, including the period. |
| `+`, `@`, `name@example.org` | Description text. |
| `@team:ops` | Context tag named `team:ops`. The tag rule applies first. |
| `who:Renée` | Metadata with key `who` and value `Renée`. |
| `Résumé:updated`, `10:30`, `Note:` | Description text. |
| `after:` | Metadata with key `after` and an empty value. Report a missing prerequisite ID. |
| `After:`, `AFTER:` | Description text. |
| `DUE:2026-12-20` | Unknown metadata. The defined key is `due`. |
| `HTTPS://example.org:8443` | Description text. |
| `url:https://example.org:8443/status` | Metadata with key `url` and value `https://example.org:8443/status`. |
| `h:2` | Metadata in `horizons.txt`. Description text in `todo.txt`. |

In `Meet at the café. @café`, the period belongs to the description, and the context name is `café`. In `Email @Maria`, the description is `Email` and the context name is `Maria`. In `Email Maria`, both tokens belong to the description.

## Repeated fields

Each occurrence of `url:`, `file:`, or `path:` supplies a separate link. For a defined field with one value, interpret the first occurrence unless the field has its own rule for repeated values. Preserve all occurrences and their order when reading or editing unrelated fields. Readers may warn about repeats. See [Repeated and unexpected fields](CONSIDERATIONS.md#repeated-and-unexpected-fields) for the field-specific rules.

## Underscores in metadata values

When writing a `who:` value from a name with spaces, write those spaces as `_`. When displaying a `who:` value, render each `_` as a space. For example, `who:Renée_Wilson` displays as `Renée Wilson`. Preserve the stored value when reading or editing another field. The `who:` convention represents spaces and literal underscores with the same character, so the original distinction cannot be recovered from the stored value.

In unknown metadata values, `_` is literal. For example, `source:team_ops` has the value `team_ops`. Preserve the exact value of an unknown field. Its value occupies one token and cannot contain any of the [token separators](#token-separators). Defined keys follow their documented value rules.

## Start dates and deadlines

When present as metadata, `t:` and `due:` take calendar dates in `YYYY-MM-DD` form. Preserve invalid or repeated values and report the affected field.

- An invalid or repeated `t:` keeps an action unavailable and prevents a tickler from activating. A tickler needs a valid `t:` to activate.
- An invalid or repeated `due:` leaves the record without a usable deadline. It does not mark the record overdue or change its availability.
- When both dates are valid and `due:` falls before `t:`, apply both dates normally. The action can already be overdue when it becomes available.

See [Dates and recurrence](README.md#dates-and-recurrence) and [Repeated and unexpected fields](CONSIDERATIONS.md#repeated-and-unexpected-fields).

## Recurrence intervals

A `rec:` value is an optional `+`, followed by a positive integer in ASCII digits and one unit `d`, `w`, `m`, or `y`. For example, `rec:1w` uses the actual completion date, while `rec:+1w` uses the previous scheduled date. A strict recurrence with `+` uses `due:` if present or `t:` otherwise. It requires a valid scheduled date.

Preserve an invalid recurrence value such as `rec:0d` or `rec:1b`. An invalid rule or an invalid or repeated `t:` or `due:` prevents a new occurrence. Successful completion still closes the record.

When completing an action with more than one `rec:` field, ask the user which value to use or whether to close without repeating. Preserve all values until the user decides. If the user selects a valid recurrence and a new occurrence is created, write only the selected `rec:` to it. Only successful completion of an action in `todo.txt` can generate a new occurrence. See [Dates and recurrence](README.md#dates-and-recurrence) for the calculation and fields of the new record.

## Time estimates

An `est:` value is a positive integer in ASCII digits followed by `m` for minutes or `h` for hours. For example, `est:30m` and `est:2h` are valid. Write an hour and a half as `est:90m`. An editor may convert fractional hours to minutes when the result is a positive whole number. Preserve an invalid stored value such as `est:1.5h` or `est:0m` and treat the record as having no estimate. See [Time estimates](README.md#time-estimates).

## Link values

In `file:` and `path:` values, use `/` between path segments. Write a space as `%20` and a literal percent sign as `%25`. For example, write `file:files/Quarterly%20Report.pdf` for `files/Quarterly Report.pdf` and `file:files/50%25off.pdf` for `files/50%off.pdf`.

When resolving a file or path link, decode percent escapes once before checking the path. Keep a percent sign that is not followed by two hexadecimal digits as written. A `file:` value must resolve from the collection directory to a file inside it. A `path:` value must be an absolute path. Preserve the stored value of an invalid or unavailable link. See [Links and files](README.md#links-and-files).

For `url:`, preserve existing percent escapes when saving and pass the stored URL to the link opener as written. For example, `url:https://example.org/My%20Report?q=a%2Fb` retains both escapes.

## Cancellation status

On a closed record, the exact token `status:cancelled` makes the outcome cancelled wherever it appears among the metadata tokens. If no such token appears, the outcome is completed. This rule takes precedence over field order. On an open record, preserve `status:` fields and leave the record open.

If a record contains multiple `status:` fields, preserve them when reading or editing unrelated fields and report a duplicate-status warning. When writing a cancellation, write one `status:cancelled`. When closing a record as successfully completed, remove every `status:cancelled` field as part of that change.

For example, `x Buy paint id:t21 status:done status:cancelled` is cancelled and has a duplicate-status warning. Reversing the order of the two fields gives the same outcome. An open record with `after:t21` remains blocked when `t21` resolves to this cancelled prerequisite.

## Archive source

In `done.txt`, `from:` identifies the source list by its filename without the `.txt` extension. For example, `from:projects` identifies `projects.txt`, and `from:waitingfor` identifies `waitingfor.txt`. When archiving from `todo.txt`, omit `from:`. Read an archived record with no `from:` as originating in `todo.txt`. See [Completion and cancellation](README.md#completion-and-cancellation).

A single `from:` field identifies the source only when its value matches the name of a GTD.txt list other than `done`, as listed in the [specification](README.md#the-files). An unrecognized value, such as `from:foo`, leaves the source unknown. Two or more `from:` fields also leave the source unknown, even when their values match. Preserve the stored fields and report the unknown source. The `todo.txt` default applies only when there is no `from:` metadata field.

## Record IDs and relationships

A record ID must match `[tpwh][0-9]+` in full. Compare the full value, including any leading zeros. Assign `t`, `p`, `w`, and `h` IDs in `todo.txt`, `projects.txt`, `waitingfor.txt`, and `horizons.txt`, respectively. Keep the assigned ID through moves and archiving.

IDs are unique across the collection. Multiple `id:` fields on a record, or the same ID on multiple records, make the open records involved unavailable and block references to the ambiguous IDs. Preserve the values for correction without picking a winner.

- In `todo.txt`, `parent:` refers to a parent action by ID. A missing or closed parent does not block the subtask through this link. Separate `after:` rules still apply.
- In `horizons.txt`, a valid `h:` level is one of `2`, `3`, `4`, or `5`. An invalid or repeated `h:` leaves the level unrecognized. A horizon's `parent:` refers to a horizon at a higher level.
- In `projects.txt`, `area:` refers to a horizon whose level is `2`.

Repeated `parent:` or `area:` fields leave the relationship inactive. A horizon link is also inactive when its target is missing, ambiguous, or at an ineligible level. Preserve the stored values in each case. Horizon links are informational and leave action availability unchanged.

If an applicable `parent:` or `area:` field contains an invalid record ID, preserve the field, report the invalid ID, and leave the link inactive, even if an existing record has the same value. When the ID is valid, determine whether the target qualifies using its current list and the relationship rules above. For example, `parent:w3` can refer to an open action that kept its ID when it moved from `waitingfor.txt` to `todo.txt`.

## Prerequisites

An `after:` field contains one or more comma-separated [record IDs](#record-ids-and-relationships). If `after:` occurs more than once, evaluate the references in every occurrence.

An empty value, an empty list element, or an element that does not match the ID grammar is an error. For example, `after:` lacks an ID, `after:t21,,t22` has an empty element, and `after:t21,abc` has an invalid ID. Keep the line as written, report which field is malformed, and keep the dependent record unavailable until the field is corrected. Apply this rule even when the remaining references are valid and satisfied.

For well-formed references, use the [dependency rules](README.md#dependencies) and [collection read rules](CONSIDERATIONS.md#records-at-the-edges-of-the-lists). A confirmed missing ID does not block the dependent record. An open, cancelled, ambiguous, or unconfirmed prerequisite blocks it. A unique, successfully completed prerequisite satisfies the dependency, including before archiving.

### Circular dependencies

To identify a cycle, follow the relationships from each waiting record to the records it waits for.

- A record waits for each open prerequisite in its `after:` fields.
- A parent action waits for each open subtask.
- An action waits for its active project if that project is blocked by its own `after:` field.

A cycle occurs when those relationships lead back to the starting record. Every open record in the cycle is blocked. Apply the [availability rules](README.md#action-availability) to the other open actions. The [collection reference cases](examples/collection-cases.json) include cycles through prerequisites, subtasks, and projects.

## Reference cases

[parsing-cases.json](examples/parsing-cases.json) gives the source list and input line for each case. The expected record contains the parsed description, status, tags, and metadata. Metadata entries are ordered as they appear in the line. Where present, `errors` and `warnings` identify the fields to report, and `available` gives the expected availability in a collection containing only the input record.
