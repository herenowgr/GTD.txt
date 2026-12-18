# Parsing examples

See the [record grammar](../GRAMMAR.md) for token rules and the [JSON reference cases](parsing-cases.json) for automated checks.

These single lines show how a record is split into its parts. They follow [The todo.txt foundation](../README.md#the-todotxt-foundation) in the specification and [Recognizing tokens](../CONSIDERATIONS.md#recognizing-tokens) in Considerations for apps. Read each line as a record in `todo.txt`. The [example collection](README.md) covers what the records mean for availability, recurrence and the archive.

## Records

| Line | Expected result |
| --- | --- |
| `2026-12-10 Email name@example.org about the invoice @computer` | The only context is `computer`. `name@example.org` is description text, because `@` does not start the token. |
| `2026-12-10 Meet Anna at 10:30 @town` | `10:30` is description text, because its key starts with a digit. |
| `2026-12-10 Sort the photos @home.` | The context is `home.`, including the period. Write `Sort the photos. @home` to put the period in the description. |
| `2026-12-10 Read https://example.org/guide` | The link is description text, not a field with the key `https`. Write it as `url:https://example.org/guide` to make it a link field. |
| `2026-12-10 Check the server url:https://example.org:8443/status` | One `url:` field. The first colon separates key and value, so the value is `https://example.org:8443/status`. |
| `2026-12-10 Read the report url:https://example.org/My%20Report?q=a%2Fb` | The URL retains `%20` and `%2F` when saved and when passed to the link opener. |
| `2026-12-10 Note: bring the + and @ signs` | No fields, projects or contexts. `Note:` has an empty value, and a lone `+` or `@` is followed by no name. |
| `2026-12-10 Sort files 1key:value a1-b_c:value _x:value` | One field, `a1-b_c` with the value `value`. `1key:value` and `_x:value` are description text, because their keys do not start with a letter. |
| `2026-12-10 Plan +ProjectA and +projecta` | The two tags are distinct because names are case-sensitive. This line exceeds the one-project limit for actions. Keep both tags as written, leave project membership unresolved, and apply the other availability rules as usual. |
| `2026-12-10 Water the garden @home color:green` | `color:green` is a field GTD.txt does not define. It is kept in place and not interpreted. |
| `2026-12-10 Stretch @home h:1` | `h:1` is description text in `todo.txt`. The action remains visible. |
| `2026-12-10 Water the herbs rec:2d rec:1w` | Both values stay in the line until the user decides. On completion, ask which recurrence to use or whether to close without repeating. If the user picks `rec:2d` on December 10, the next occurrence has `t:2026-12-12` and only one `rec:` field, `rec:2d`. |
| `2026-12-10 Book the room due:2027-02-30` | The `due:` date does not exist. It stays in the line, and the record is never overdue. |

## Priority, dates and closure

| Line | Expected result |
| --- | --- |
| `(A) 2026-12-10 Call the electrician +home_renovation @phone` | Priority A and the creation date 2026-12-10. |
| `2027-02-30 Call the dentist` | Open with no valid creation date. Keep the line and tell the user that `2027-02-30` does not exist. |
| `2026-12-10 (B) Priority after the date` | No priority. On an open record, priority counts only at the start of the line, so `(B)` is description text. |
| `2026-12-10 Call (B) back` | No priority. `(B)` is description text. |
| `(a) 2026-12-10 Lowercase priority` | No priority and no creation date. Priorities are uppercase, so `(a)` and the date after it are description text. |
| `x 2026-12-12 2026-12-10 Send the report status:done` | Closed and completed, with the closure date 2026-12-12 and the creation date 2026-12-10. `status:done` is not defined, so the record counts as completed, and the value is kept. |
| `x 2026-12-11 2026-12-10 Buy spare decorations status:cancelled` | Closed and cancelled. |
| `2026-12-10 Buy spare decorations status:cancelled` | Open. Keep the field as written. |
| `x 2026-12-05 Pay the water bill` | Closed, with the closure date 2026-12-05. The creation date is unspecified. |
| `x Return the library books` | Closed, with no dates. |
| `x (A) Return the library books` | Closed, with priority A and no dates. |
| `x (A) 2026-12-12 2026-12-10 Call the venue` | Closed, with priority A, closure date 2026-12-12, and creation date 2026-12-10. |
| `x 2026-12-11 2026-12-10 (B) Call Maria` | Closed, with no priority. `(B)` is part of the description. |
| `x (A) 2027-02-30 2027-02-10 Call the venue` | Closed, with priority A and creation date 2027-02-10. The closure date is unspecified. Keep the line and tell the user that `2027-02-30` does not exist. |
| `X 2026-12-10 Capital X` | Open. Only a lowercase `x` followed by a space closes a record, so `X` and the date after it are description text. |
| `x<TAB>2026-12-10 Return the keys`, with a tab after `x` | Open. An app may ask whether the task is complete. |
| `xylophone lessons` | Open, with no dates. The `x` is not followed by a space. |

## Files

| Content | Expected result |
| --- | --- |
| A file that starts with a byte order mark | The mark is not part of the first record. |
| Lines that end with CRLF | Each line is read as with LF. Rewriting the file keeps CRLF. |
| A blank line, or a line with only spaces or tabs | Not a record. Rewriting the file keeps the line. |
