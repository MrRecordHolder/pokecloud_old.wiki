| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |
<br>
# Welcome to PokeCloud!
This guide will help you get your community up and running using PokeCloud.<br>
### Inviting PokeCloud
Join the Discord [here](https://discord.gg/2st78mT) to invite the bot to your server.<br>
PokeCloud will create 2 channels upon joining your server.<br>
1. **pokecloud-admin** - Used to edit server settings, create new data to save and receive important updates from the developer. 
2. **view-nests-here** - Used to list, update and report nests. Everyone can READ MESSAGES in this channel however they can not SEND MESSAGES. To adjust to your server just edit the channels permissions.<br>
### Server Settings<br>
Now that the bot is in your server, lets begin setting your servers active city and state. These settings can be changed before creating a new nest to set that nests default city and state.<br>
Now we **need** to set the admin role for using PokeCloud. Without this role, users can NOT use any data creation commands. The role name must be typed EXACTLY how it is in your servers roles (case sensitive) without the @ symbol.<br>
**Admin Role:** `$set-admin-role Admin Team` - Sets your servers bot admin role to "@Admin Team"<br><br>
Now that the role is set, you can grant it to users by using the command below.<br>
**Grant Admin Role:** `$grant-admin-role @username` - Grants your servers bot admin role to the tagged user.<br><br>
If you would like to change the default prefix from **$** use the following command.<br>
**Set Prefix:** `$set-prefix !` - Sets yours servers default prefix to **!**.<br>