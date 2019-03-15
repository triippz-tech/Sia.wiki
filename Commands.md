### **This is a summary of all of Sia's commands. Arguments surrounded by `<>` are required, and arguments surrounded by `[]` are optional. Do not include `<>` nor `[]` when running commands!**

# 📜 **General Commands**

`/about`
Shows information about the bot, including its version number, some features, and a few statistics.

`/invite`
Provides Sia's invite link. If you are having trouble inviting Sia, make sure you are correctly logged in at https://discordapp.com/login

`/ping`
Checks Sia's latency.

`/roleinfo <role>`
Shows information about a role.

`/serverinfo`
Shows information about the server this command is used in.

`/userinfo [user]`
Shows information about the provided user, or yourself if you don't include any arguments.

# 📜 **Moderation Commands**

### **These commands can be run if a user's native Discord permissions would allow using the command, or if they have the designated mod role (see the Settings commands below).**

`/kick <@users or user IDs...> [reason]`
Kicks all of the provided users (or user IDs). If a reason is included, that reason is used in the audit log and moderation log.

`/ban <@users or user IDs...> [time] [reason]`
Bans all of the provided users (or user IDs). If a length of time is included, the users will be unbanned after the provided time. If a reason is included, that reason is used in the audit log and moderation log.

`/softban <@users or user IDs...> [reason]`
Bans and then immediately unbans all the provided users. This is useful to simultaneously kick a user and clean all of their recent messages. If a reason is included, that reason is used in the audit log and moderation log.

`/unban <@users or user IDs...> [reason]`
Unbans users.

`/clean <parameters>`
Cleans all messages in the current channel matching the given parameters. See Cleaning Messages for more detailed information about this command.

`/voicekick <@users or user IDs...>`
Creates a temporary voice channel, moves the provided users into it, and then deletes the channel, effectively kicking them from voice.

`/voicemove [channel]`
Puts Sia into the specified voice channel (or your current channel if no arguments are provided) and waits. When you drag Sia to a new channel, he will drag all users in the current channel to the new channel.

`/mute <@users or user IDs...> [time] [reason]`
Gives the 'Muted' role to all of the provided users. If a length of time is included, the users will be unmuted after the provided time. If a reason is included, that reason is used in the audit log and moderation log.

`/unmute <@users or user IDs...> [reason]`
Removes the 'Muted' role from all of the provided users. If a reason is included, that reason is used in the audit log and moderation log.

`/raidmode [ON | OFF] [reason]`
Enables or disables Anti-Raid Mode. If no arguments are included, it will show if Anti-Raid Mode is currently active. During Anti-Raid Mode, the server's verification will be increased (no higher than Tableflip) and all users that attempt to join the server will be informed that the server is under lockdown and then kicked. See Anti-Raid Mode for more information.

`/strike [number] <@users or user IDs...> <reason>`
Gives the specified number of strikes (or 1 if not specified) to the provided users. Each user will receive a private message warning them about the accumulated strikes and reason.

`/pardon [number] <@users or user IDs...> <reason>`
Removes the specified number of strikes (or 1 if not specified) to the provided users. Each user will receive a private message letting them know of the pardon and reason.

`/check <user>`
Checks how many strikes a user has, as well as their current mute and/or ban status, if available.

`/reason [case number] <reason>`
Edits a reason in the Moderation Log. If no case number is provided, Sia will search the log for the most-recent case that has no provided reason.

# 📜 **Music Commands**
### **These commands are related to playing music, available to all users. If a TextChannel is set, these commands can only be used in that channel.**

`/nowplaying (or np or current)`
Shows information about the song that is currently playing (name, user that added it, current timestamp, and song URL)

`/play`
Shows the play commands. If the player is paused, it resumes the player.

`/play <URL>`
Plays the song or stream at the provided URL. Supported locations include (but are not limited to): YouTube (and playlists), SoundCloud, BandCamp, Vimeo, and Twitch. Local files or URLs of the following formats are also supported: MP3, FLAC, WAV, Matroska/WebM (AAC, Opus or Vorbis codecs), MP4/M4A (AAC codec), OGG streams (Opus, Vorbis and FLAC codecs), AAC streams, Stream playlists (M3U and PLS)

`/play <song name>`
Plays the top YouTube result for the specified song name

`/play playlist <playlistname> (or play pl <playlistname>)`
Plays all songs in the specified playlist. There must already be a created playlist for the User or a Default Guild Playlist

`/playlist`
Displays various playlist commands for users

`/gplaylist`
Displays various playlist commands for guilds.

`/queue [pagenum] (or list [pagenum])`
Shows songs in the queue. If no page number is provided, it defaults to the first page.

`/remove <songnum> (or delete <songnum>)`
Removes the song at the provided position in the queue. You can only remove songs that you added, unless you are an Admin or have the specified DJ role.

`/remove all (or delete all)`
Removes all songs that you have added to the queue

`/search <query> (or ytsearch <query>)`
Shows the top YouTube results for a search and allows you to select one to add to the queue

`/scsearch <query>`
Shows the top SoundCloud results for a search and allows you to select one to add to the queue

`/shuffle`
Shuffles (changes the order, randomly) of songs that you have added to the queue

`/skip (or voteskip)`
Skips a song if you added it. If you didn't add it, it adds your vote to skip it. Approximately 60% of active listeners need to vote to skip a song for it to be skipped.

# 📜 **DJ Commands**
### **All Admins can automatically use DJ commands. Admins can also assign one server role to be the "DJ role," which allows anyone with that role to use these commands as well.**

`/forceskip (or modskip)`
Forcibly skips the current song, regardless of who added it and how many votes there are to skip it

`/pause`
Pauses the player. The player remains paused until a DJ or Admin uses the play command

`/playnext <song name | URL>`
Places a single song at the front of the queue to play next (or begins playing if nothing is currently playing)

`/repeat [on | off]`
Puts the player in (or takes it out of) repeat mode. In repeat mode, when songs end naturally (not removed or skipped), they get put back into the queue.

`/skipto <position>`
Skips forward in the queue to the provided song number, playing that song and removing any songs before that from the queue

`/stop`
Clears the queue, ends the current song, and leaves the voice channel

`/volume [0-150] (or vol [0-150])`
Shows or sets the current volume. For best performance, it is recommended to leave this at 100 and adjust volume on an individual basis within Discord

# 📜 **Music Admin Commands**
Admin commands can be used by anyone with the Manage Server permission.

`/setdj <rolename>`
Sets the DJ role. Users with this role will be able to use DJ commands.

`/setdj none`
Clears the DJ role. Only Admins will be able to use the DJ commands.

`/settc <channel>`
Sets the text channel for music commands. Using music commands in other channels will result in them being deleted (if possible), and a warning sent via DMs to use the correct channel. Additionally, if the bot has the Manage Channel permission in the set channel, it will adjust the topic to show the current track.

`/settc none`
Clears the text channel

`/setvc <channel>`
Sets the voice channel for playing music. When set, the bot will only connect to the specified channel when users attempt to play music.

`/setvc none`
Clears the voice channel for playing music. This means that users can play music from any channel that the bot can connect to (if the bot is not already in a different channel)

# 📜 **Music Admin Commands**
### These commands can only be used by the guild (server) owner 

`/autoplaylist <playlistname>`
Sets the default playlist for the server, which plays when the queue is empty and when the bot starts up (identical to playlist setdefault)

`/playlist append <playlistname> <item> | [item] | [item]...`
Adds items to an existing playlist. Items must be urls. To add a YouTube search, it must be in the form "ytsearch:query". For a SoundCloud search, use "scsearch:query".

`/playlist delete <playlistname>`
Deletes the playlist file for a playlist

`/playlist make <playlistname>`
Creates a new, empty playlist

`/playlist setdefault <playlistname>`
Sets the default playlist for the server, which plays when the queue is empty and when the bot starts up

`/playlist setdefault none`
Clears the default playlist

# 📜 **Guild (server) Moderator Settings Commands**

### **These commands control various Sia settings within a Guild(Server). The Manage Server permission is needed to use these commands.**

`/setup`
Performs server setup. See Getting Started for more information.

`/punishment <number> <action> [time]`
Sets the punishment to be given when a certain number of strikes is reached. Valid actions are None, Mute, Kick, Softban, and Ban. Mute and Ban can also have time values associated with them. See Strikes for more information.

`/messagelog <#channel or OFF>`
Sets the channel to which message edits and deletes will be logged.

`/modlog <#channel or OFF>`
Sets the channel to which moderation actions will be logged.

`/serverlog <#channel or OFF>`
Sets the channel to which server activity (joins, leaves, name changes) will be logged.

`/voicelog <#channel or OFF>`
Sets the channel to which voice joins, leaves and changes will be logged.

`/avatarlog <#channel or OFF>`
Sets the channel to which avatar changes of members are logged. This feature is only available with Sia Pro.

`/timezone <zone>`
Sets the timezone for the serverlog, messagelog, and modlog timestamps. See Log Timezone for more information.

`/modrole <role>`
Sets the moderation role for the server. Any user with this role can perform moderation commands, even if they do not normally have the necessary permissions.

`/prefix <prefix or NONE>`
Sets a custom prefix for the server. The default prefix (`/) will still work and cannot be removed.

`/settings`
Shows the server's current settings.

# 📜 **Automod Commands**

### **Please see the Auto Moderation page for more in-depth descriptions of these features. All of these commands require the Manage Server permission to use.**

`/antiinvite <strikes>`
Sets the number of strikes a user receives when they post a Discord invite link

`/anticopypasta <strikes>`
Sets the number of strikes a user receives when they post a copypasta

`/antieveryone <strikes>`
Sets the number of strikes a user receives when attempting to ping everyone/here

`/antireferral <strikes>`
Sets the number of strikes a user received for posting referral links and other malicious links.

`/maxmentions <number | OFF>`
Sets the maximum unique, non-bot mentions a user can send in a single message. Any message containing more than the maximum will be deleted, and users will receive one strike for every additional mention.

`/maxlines <number | OFF>`
Sets the maximum number of lines a message can be. Any message containing more than the maximum will be deleted, and users will receive one strike for every additional line.

`/maxmentions role <number | OFF>`
Sets the maximum unique, mentionable role mentions a user can send in a single message. Any message containing more than the maximum will be deleted, and users will receive one strike for every additional mention.

`/antiduplicate <strike threshold> [delete threshold] [strikes]`
Sets the values to control and punish duplicate messages. <strike threshold> determines when duplicate messages will start accumulating strikes. Once the strike threshold is met, users will receive [strikes] strikes (default 1) for each additional duplicate sent. Any duplicate exceeding the [delete threshold] will be deleted.

`/autodehoist <character | OFF>`
Sets the character such that users setting their nickname (or username if they have no nickname) will be 'dehoisted,' or moved lower in the member list. This is useful for preventing people from using certain nicknames to put themselves higher in the member list.

`/resolvelinks <ON | OFF>`
Enables or disables resolving links (redirect links) for invite and referral links. This feature is only available with Sia Pro.

`/autoraidmode <ON | OFF | joins/seconds>`
Configures Sia to automatically enable Anti-Raid Mode when it senses a raid. Setting joins/seconds will enable Anti-Raid Mode if there are at least joins new joins to the server within seconds seconds. Setting this to ON uses 10 joins in 10 seconds.

`/ignore <role | channel>`
Sets the Auto-Moderator to ignore all users with a specific role, or all messages in a specific channel. Run this command without arguments to show the current ignore list. See Ignoring Roles and Channels for more info.

`/unignore <role | channel>`
Removes a role or channel from the ignore list. See Ignoring Roles and Channels for more info.

# 📜 **Tools Commands**

### **These commands provide other useful tools for moderation and server management.**

`/announce <#channel> <rolename> | <message>`

Pings a role with an announcement in the specified channel. If the role is not mentionable, it will make it mentionable in order to send the message, and then make it unmentionable again.
Examples:

`/announce #updates UpdateRoleName | Hey guys this is an update`

`/announce update_channel_name Role Name | This is an announcement!`

`/announce #announcements Members | Hey members, check this out!!`

`/audit <ALL | FROM | ACTION> [user or action]`

Finds recent audit log entries (all entries, entries from a certain user, or entries of a specific action type) and displays them in a mobile-friendly format.

`/dehoist [symbol]`
Modifies the nickname of any user using a symbol (such as !) to put their name at the top of the member list. By default, this will dehoist any member with names starting with !.

`/inviteprune [max uses]`
Deletes any invites with uses less than or equal to the provided number. By default, this will prune invites with 0 or 1 uses.

`/lookup <ID | invite>`
Finds information about a user or guild via ID (for either) or an invite code (for guilds only). All information found in this way is information that Discord makes publicly-available, and is not impacted by Sia being in the guilds nor having mutual servers with the user.


# 📜 **Entertainment Commands**

### These are just some fun commands for individuals within a Guild(Server)

`/gif [search query]`
Searches for a gif based on a query parameter

# 📜 **Informational Commands**

### These are commands which provide information from across the web

`/cryptoadmin` 
Show CryptoCompare API information in debug (Bot Owner ONLY)

`/crypto -coin <XLM> -cur [BTC] -cur [USD]`
Look up crypto specific information (Must use ticker): 
- Single Coin, Single Price: `/crypto -coin XLM -cur USD`
- Single Coin, Multiple Prices: `/crypto -coin XLM -cur USD -cur BTC -cur EUR`

`/cryptoinfo <Coin_Ticker>  ex. /cryptoinfo XLM `
Searches for information for a particular coin

`/cryptonews <searchword>`
Crypto Currency news!
- To view the top 5 news stories of the day use: `/cnews`
- To try to find an article based off of a keyword use: `/cnews [keyword]`

`/weather <now/forecast> <zip code> [C/F]`
Finds the current or 5 day forecast by a zip code. Only tested for US towns.



