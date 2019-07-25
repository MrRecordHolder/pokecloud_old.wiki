## Managing Nests

This guide will help you manage nests on your communities Discord server. Before continuing, be sure you have setup your community using the [community setup guide](https://github.com/MrRecordHolder/pokecloud/wiki/Community-Setup-Guide).

### Create Nest
When creating a nest you can provide the amount of Pokestops, Gyms and spawns after the nest name by separating these arguments with a `,`. The only required argument is the `nest name` as shown below.

*KEY: < > = required, [ ] = optional*

| Command | Description |
| --- | --- |
| `$create-nest <nest name>, [pokestops], [gyms], [spawns]` | Creates a new nest with the specified information |

Example:
![](https://github.com/MrRecordHolder/pokecloud/blob/master/example/photos/create-nest-all.png?raw=true)

If you want to provide just the amount of Pokestops and Gyms you can do that too!
```
$create-nest pokecloud park, 6, 2
```

You can even provide the Pokestops and Spawns while leaving the Gyms unknown...
```
$create-nest pokecloud park, 6, ?, 8
```

If you notice above, once you create a nest, the message will be deleted after 30 seconds. This is to keep your admin channel clean and to cause less confusion while managing your communities nest. Repeat the above creation process for each nest you community covers. If your server covers multiple cities, change your active city as you create nests using [this command](https://github.com/MrRecordHolder/pokecloud/wiki/Community-Setup-Guide#location).

Upon creating the nest, PokeCloud will attempt to find directions automatically using the nest name, city and state. Once the link is clicked, the users current location will be used to generate instant directions. The users location is used solely by Google NOT PokeCloud.

### List Nest
This is a very important step! Using this command inside your communities nest channel will list the nest you just created above. If you created multiple nests, you will have to list each nest or run a command to list them all. These command MUST be used in your communities nest channel only. Once listed, the id of the message will be saved in your nestSettings and this nest will be able to receive reports and updates. 

| Command | Description |
| --- | --- |
| `$list-nest pokecloud park` | Lists the nest Pokecloud Park in your communities nest channel |
| `$list-all-nests` | Lists all nests created by your community in alphabetical order |

### Report Nest
Use this command to report a Pokemon nesting at the nest you created and listed above. This command can NOT be used until you list the nest in your communities nest channel. The Pokemon being reported must exist and be able to nest in Pokemon GO.

| Command | Description |
| --- | --- |
| `$report-nest pokecloud park, pikachu` | Reports a Pikachu nesting at Pokecloud Park |

Example:
![](https://github.com/MrRecordHolder/pokecloud/blob/master/example/photos/rn-pikachu.png?raw=true)

As you can see above, we successfully reported a Pikachu nest at Pokecloud Park! Congratulations, the original mission of this bot is now complete. Any user with the [@Admin Team](https://github.com/MrRecordHolder/pokecloud/wiki/Community-Setup-Guide#admin-role) role can now update your communities nest.

### Update Nest
As we all, the amount of Pokestops and Gyms can change based on portal creations on Ingress and now Pokestop Nominations in Pokemon GO. Spawns can also change during events, per report, after Niantic's OSM updates, etc... You can update the nest you listed in your communities nest channel. 

Must be used in the same channel you listed the nest in. This command is a per admin command; meaning, you don't want others typing in the same channel while updating a nest. Here is why...

![](https://github.com/MrRecordHolder/pokecloud/blob/master/example/photos/update-nest.png?raw=true)

You will use reaction emoji's to choose what information you want to update. Once the reaction is pressed, PokeCloud will respond with a question and wait for an answer.

![](https://github.com/MrRecordHolder/pokecloud/blob/master/example/photos/update-nest-p.png?raw=true)

If another user sends a message in the same channel during this part of the update, it will save that information instead of what you intended. This is a cool interactive way to save information and shouldn't be an issue as admins should always communicate.

### Report Migration
Must be used in the same channel you listed all nests in. Running this command will set ALL nests created by your server back to the "unreported" state displaying the grass icon rather than the Pokemon icon. In this process, PokeCloud will save the last reported Pokemon for future usage.

| Command | Description |
| --- | --- |
| `$report-migration` | Resets all nests back to the "unreported" state |

### Revert Migration
Must be used in the same channel you listed all nests in. This is great for events that happen in-between a migration. See the below example for a better explanation...

Example:
_Today is Monday. A migration happens Thursday. A in-game event begun on Tuesday and caused a nest migration. The event ended on Wednesday and nests migrated again._

Use this command to revert ALL nests back to the Pokemon that were reported _"Tuesday"_ before the migration was reported.

| Command | Description |
| --- | --- |
| `$revert-migration` | Resets all nests back to the previous reported Pokemon at the last migration. |