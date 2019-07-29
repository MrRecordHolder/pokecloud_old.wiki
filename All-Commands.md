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

**Permissions:** Admin Role

**Channel:** Nest

### $report-nest| $rn
Report a Pokemon nesting at a park created by this community.

**Usage:** `$report-nest <nest name>, <pokemon>`

**Example:** `$rn hilton park, pikachu` reports a Pikachu nest at Hilton Park.

**Permissions:** Admin Role

**Channel:** Nest

### $revert-migration| $revmig
Revert a migration for all nests created by this server. This will revert all nest back to the previous reported Pokemon from the last nest migration. All nests listed in the nest channel will update live and search results will be updated for the next search.

**Usage:** `$revert-migration`

**Example:** `$revmig`

**Permissions:** Admin Role

**Channel:** Nest

### $search-nests| $sn
Search the entire PokeCloud database.

**Usage:** `$search-nest <argument>, <search term>`

**Arguments:** `city` | `state` | `pokemon`

**Example:** `$sn city, houston` returns all nests located in in a city "Houston"

**Example 2:** `$sn pokemon, pikachu` returns all nests with reports of "Pikachu"

**Permissions:** Any

**Channel:** Any

### $update-nest | $un
Responds with a new message to react to to update data on a specific nest created by this community.

**Usage:** `$update-nest <nest name>`

**Example:** `$un hilton park` responds with a new message to react on to update Hilton Park data.

**Permissions:** Admin Role

**Channel:** Nest

### $view-nest | $vn
Views all data saved on a specific nest created by this community.

**Usage:** `$view-nest <nest name>`

**Example:** `$vn hilton park` views all saved data on Hilton Park.

**Permissions:** Any

**Channel:** Any

# Server Settings

### $grant-admin-role | $gar
Grant any member of this server admin access to PokeCloud features.

**Usage:** `$grant-admin-role <@user>`

**Example:** `$grant-admin-role @AshCatchem` grants AshCatchem the PokeCloud admin role set for this server.

**Permissions:** Administrator

**Channel:** Admin

### $set-admin-channel | $sac
Set a default channel for PokeCloud admin bot commands. This channel will also receive important updates about PokeCloud.

**Usage:** `$set-admin-channel <channel id>`

**Example:** `$sac 0000000000000` sets the admin channel id.

**Permissions:** Administrator

**Channel:** Admin

### $set-admin-role | $sar
Sets this servers default admin role that can interact with certain PokeCloud features. Only one role is allowed. Do __not__ use the @ symbol. Roles are case sensitive. 

**Usage:** `$set-admin-role <Role name>`

**Example:** `$sar Admin Team` sets the role "Admin Team" as the default PokeCloud admin role.

**Permissions:** Administrator

**Channel:** Admin

### $set-city | $sc
Sets this servers default city for creating new nests.

**Usage:** `$set-city <city name>`

**Example:** `$sc atlanta` sets the default city as "Atlanta" for this server.

**Permissions:** Administrator

**Channel:** Admin

### $set-nest-channel| $snc
Sets this servers default nest channel.

**Usage:** `$set-nest-channel <channel id>`

**Example:** `$snc 0000000000` sets the default nest channel for this server.

**Permissions:** Administrator

**Channel:** Admin

### $set-prerfix | $sprefix
Sets this servers default prefix.

**Usage:** `$set-prefix <prefix>`

**Example:** `$sc ?` sets the default prefix as "?" for this server.

**Permissions:** Administrator

**Channel:** Admin

### $set-state| $ss
Sets this servers default state for creating new nests.

**Usage:** `$set-state<full state name>`

**Example:** `$ss georgia` sets the default state as "Georgia" for this server.

**Permissions:** Admin Role

**Channel:** Admin

### $view-settings | $vs
View all settings for this server.

**Usage:** `$view-settings`

**Example:** `$vs`

**Permissions:** Admin Role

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