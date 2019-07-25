## Welcome To PokeCloud!

This guide will help you get your community up and running using the bot in your Discord server. Features are built with customization to each server it's in so it gives the server owner a sense of control and power along with admin team. 

### Inviting PokeCloud
Join the Discord [here](https://discord.gg/2st78mT) to invite the bot to your server. PokeCloud will create 2 channels upon joining your server. The channels will be at the very top of your channels list. Feel free to move them where ever you want them but be sure PokeCloud has `read` and `send` message permissions. See below for re-naming rules.

1. **pokecloud-admin** - Used to edit server settings, create new data to save and receive important updates from the developer. DO NOT RENAME THIS CHANNEL
2. **view-nests-here** - Used to list, update and report nests. Everyone can READ MESSAGES in this channel however they can not SEND MESSAGES. To adjust to your server just edit the channels permissions. THIS CHANNEL CAN BE RENAMED.

## Server Settings

### Prefix
The prefix is what makes the bot listen for commands. By default this is set to `$` but you can change this to be the same or different then other bots on your server.

| Command | Description |
| --- | --- |
| `$set-prefix ?` | Sets your servers default prefix to ? |

### Location
Now that the bot is in your server, lets begin setting your servers active city and state. These settings can be changed before creating a new nest to set that nests default city and state.

| Command | Description |
| --- | --- |
| `$set-city atlanta` | Sets your servers active city to Atlanta |
| `$set-state georgia` | Sets your servers active state to Georgia |

### Admin Role
Every server must define an admin role. Without this role, users can NOT use any data creation commands. The role name must be typed EXACTLY how it is in your servers roles (case sensitive) without the @ symbol.

| Command | Description |
| --- | --- |
| `$set-admin-role Admin Team` | Sets your servers bot admin role to @Admin Team |

Now that the role is set, you can grant it to users that you want to allow to use data creation commands for your server. You will only need to grant users the role IF they don't already have it. You can also remove the admin role from any user.

| Command | Description |
| --- | --- |
| `$grant-admin-role @username` | Grants your servers bot admin role to the tagged user |
| `$remove-admin-role @username` | Removes your servers bot admin role from the tagged user |

### Now move on to the [nest guide](https://github.com/MrRecordHolder/pokecloud/wiki/Nest-Setup-Guide).