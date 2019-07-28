**KEY: < > is REQUIRED, [ ] is OPTIONAL**

Each usage below will display the full command and each example blow will display the command alias. Either or can be used to make the command work.

# Nests

### $create-nest | $cn
Creates a new public nest that only this community can update/report. When creating a nest the amount of pokestops, gyms and spawns can optionally be provided after the nest name by separating each with a comma. A **?** can be used for any optional input.

**Usage:** `$create-nest <nest name>, [pokestops], [gyms], [spawns]`

**Example:** `$cn hilton park, 5, ?, 7` creates a new nest called Hilton Park with 5 pokestops, ? gyms and 7 average spawns per visit.

**Permissions:** Admin Role

**Channel:** Admin

### $delete-nest | $dn
Delete an existing public nest created by this community. A nest can **not** be recovered once deleted.

**Usage:** `$delete-nest <nest name>`

**Example:** `$dn hilton park` deletes Hilton Park from the database.

**Permissions:** Admin Role

**Channel:** Admin

**Channel:** Admin

### $list-all-nests | $lan
Lists all nests created by this community in alphabetical order.

**Usage:** `$list-all-nests`

**Example:** `$lan`

**Permissions:** Admin Role

**Channel:** Nest

### $list-nest | $ln
List a nest created by this community.

**Usage:** `$list-nest <nest name>`

**Example:** `$ln hilton park`

**Permissions:** Admin Role

**Channel:** Nest

### $nests | $n
Displays a search result for nests created by this community along with directions and the nesting species.

**Usage:** `$nests`

**Example:** `$n`

**Permissions:** Any

**Channel:** Any

### $report-migration| $repmig
Report a migration for all nests created by this server. All nests listed in the nest channel will update live and search results will be updated for the next search.

**Usage:** `$report-migration`

**Example:** `$repmig`

**Permissions:** Administrator

**Channel:** Nest

### $revert-migration| $revmig
Revert a migration for all nests created by this server. This will revert all nest back to the previous reported Pokemon from the last nest migration. All nests listed in the nest channel will update live and search results will be updated for the next search.

**Usage:** `$revert-migration`

**Example:** `$revmig`

**Permissions:** Administrator

**Channel:** Nest

# Server Settings

### $grant-admin-role | $gar

**Usage:** `$grant-admin-role <@user>`

**Example:** `$grant-admin-role @AshCatchem` grants AshCatchem the PokeCloud admin role set for this server.

**Permissions:** Administrator

**Channel:** Admin

# Utilities

### $help | $h

**Usage:** `$help [command name]`

**Example:** `$help` returns a list of all commands.

**Example 2:** `$help create-nest` returns detailed help info for the command `create-nest`

**Permissions:** Any

**Channel:** Any

### $nickname | $nick

**Usage:** `$nickname <Your Name Here>`

**Example:** `$nick AshCatchem`

**Permissions:** Any

**Channel:** Any

### $remind-lucky-egg | $rle
Set a reminder to get a private message notification from PokeCloud that a lucky egg is expiring. Best use is to set this reminder then drop the lucky egg in-game.

**Usage:** `$remind-lucky-egg`

**Example:** `$rle`

**Permissions:** Any

**Channel:** Any

### $remind-starpiece | $rsp
Set a reminder to get a private message notification from PokeCloud that a starpiece is expiring. Best use is to set this reminder then drop the starpiece in-game.

**Usage:** `$remind-starpiece`

**Example:** `$rsp`

**Permissions:** Any

**Channel:** Any