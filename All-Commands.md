**KEY: < > is REQUIRED, [ ] is OPTIONAL**

Each usage below will display the full command and each example blow will display the command alias. Either or can be used to make the command work.

# Nests

### $create-nest | $cn
Creates a new public nest that only this community can update/report. When creating a nest the amount of pokestops, gyms and spawns can optionally be provided after the nest name by separating each with a comma. A **?** can be used for any optional input.

**Usage:** `$create-nest <nest name>, [pokestops], [gyms], [spawns]`

**Example:** `$cn hilton park, 5, ?, 7` creates a new nest called Hilton Park with 5 pokestops, ? gyms and 7 average spawns per visit.

**Permissions:** Administrator

**Channel:** Admin

### $delete-nest | $dn
Delete an existing public nest created by this community. A nest can **not** be recovered once deleted.

**Usage:** `$delete-nest <nest name>`

**Example:** `$dn hilton park` deletes Hilton Park from the database.

**Permissions:** Administrator

**Channel:** Admin