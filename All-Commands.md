### $create-nest | $cn
Creates a new public nest that only this community can update/report. When creating a nest the amount of pokestops, gyms and spawns can optionally be provided after the nest name by separating each with a comma. A **?** can be used for any optional input.

| Usage | Permission | Channel |
| --- | --- | --- |
| `$create-nest <nest name>, [pokestops], [gyms], [spawns]` | Administrator | Admin |

**Example:** `$cn hilton park, 5, ?, 7` creates a new nest called Hilton Park with 5 pokestops, ? gyms and 7 average spawns per visit/hour.

### $delete-nest | $dn
Delete an existing public nest created by this community. A nest can **not** be recovered once deleted.

| Usage | Permission | Channel |
| --- | --- | --- |
| `$delete-nest <nest name>` | Administrator | Admin |