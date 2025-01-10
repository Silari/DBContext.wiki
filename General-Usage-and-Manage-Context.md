# Usage of the Bot
The bot responds to commands that start with a mention - @PicartoWatch for the official instance - followed by the context you wish to activate, then the command to activate in that context. **For 1.5** the bot uses slash commands - typing a slash will list all available modules and subcommands. Typically the command would be followed by additional parameters, but that can vary by command. For instance, to activate the help context, you would say "@PicartoWatch help" **or for 1.5** /help help. The bot listens for commands in ALL channels it can see, though some responses may be in a different channel depending on configuration, or in a DM to the user if the bot lacks send message permissions in the channel. **For 1.5** most responses are now ephemeral messages, shown only to the user activating the command. Most have a button that allows you to have the bot send the message to the current channel, in case you want the response to be permanent and public.

The bot will only listen to commands from users who either possess the Manage Guild permission, or have a role named 'StreamManage'. The settings and permissions granted by the role do not matter, and can be set to whatever you need. The 'manage' context detailed below can automatically create and assign/remove this role for you.

Most contexts should default to displaying help if no command is given, and should have a help command to clarify the available commands. Note that most commands, context names, options, and parameters are case-sensitive. Typically, lowercase is used for the bot's commands and options. **For 1.5** Discord will show descriptions of commands and parameters as you type the slash command. 

# Built-In Contexts
There are 3 built-in contexts included as part of the core dbcontext code - help, debug, and manage. 'help' only covers general bot help, and generally just provides a link to this repository and wiki. It includes an 'invite' command that provides the bot's invite link as well. 'debug' is used for testing and includes commands to send a message to all listening channels for important announcements - generally updates, long down times, upcoming breaking changes, etc. It's use is restricted to the bot developer.

# Manage Context
The 'manage' context is used to control who can access bot commands and the notification system. It also has some commands to check it's own permissions, as well as setup a channel to be used for announcement. Most of its functionality requires the bot have the Manage Roles permission. If the permission is not given, attempting to use commands that require it will prompt a message stating they are disabled. Using the 'manage help' command will check for common permission issues, and prompt the user to correct any issues that it finds.
## Available Commands for manage context

### help
Gives a list of the available commands with a short description. The message also includes a notification if the bot does not have the Manage Roles permission, as it's needed for most of this context's commands.

### perms \<Optional ChannelMention\>
Checks that the bot has all it's needed permissions, including a higher position than the manage and notify roles if they exist. The bot will respond with a message indicating no permissions are missing, or will list any permissions that are missing along with the reason the permission is needed by the bot/what features won't work unless the permission is restored. If a channel is mentioned, the bot will check if it specifically has send permission for that channel (taking into account all roles and overrides), otherwise it will check if it has the guild wide send permission. If the bot lacks send permissions, it will attempt to DM the response to the user sending the command instead.

### check \<user\> \<user\> ...
Checks if one or more usernames have access to bot commands. If a user has the Manage Server permission, their name will be listed followed by ":manage". If they do not, but have the required role, they are listed followed by ":role". Users without permissions are listed separately. Bot users never have permission to use the bot, and are followed by ":bot". A third list is used for any users not found in the server.

### setupchan \<One or more ChannelMentions\>
Creates the 'StreamManage' role if not already present, then on each channel mentioned sets the following overrides: 
* @everyone role: Allow: Read Messages. Deny: Send Messages
* StreamManage role: Allow: Read Messages, Send Messages
* Bot user: Allow: Read Messages, Send Messages
In short, it sets up a read only channel for announcements, while still allowing the bot and users who manage it to speak there. This is a typical setup for many servers for their announcement channel, and saves time setting it up manually. It is not required, and manual editing afterwards won't cause any issues with the bot as long as its permissions are maintained.

### add \<user\> \<user\> ...
Makes the 'StreamManage' role if not already present, then adds it to the given users. Added and not found users are listed separately in the output. Note that bot accounts are NEVER allowed to access commands regardless of role/permissions.

### remove \<user\> \<user\> ...
Removes the required role to access bot commands from the given users. Removed and not found users are listed separately in the output.

### notifyon
This enables the notification system for all contexts which use it. It creates the StreamNotify role if not already present and gives it only the mentionable attribute. It then sends a message to the channel where the command was given, pins it, and adds the 🔉 (: sound :) reaction to it. Users can add that reaction to the message to be given the StreamNotify role, and while the setting is active all announcements will mention the StreamNotify role. If the setting is already active, it will check if it's message is still available, and recreate the StreamNotify role if needed. If an issue is found it will be included in the response. Unsetting the 🔉 (: sound :) reaction will make the bot remove it from the user. Additionally, setting the :mute: (: mute :) reaction will remove the role as an alternative if the normal method isn't working.

The built in contexts of picarto, twitch, and piczel can use the notifyoff option to turn off the setting individually. Setting the notify option for the context will cause it to rely on the global setting for notifications again. Setting this option overrides the notifyrole option.

### notifyrole \<roletouse\>
This causes the bot to mention the given role when announcements are made, instead of using the built-in and managed notification role that notifyon uses. You CAN NOT use the @everyone role due to Discord limitations. This is useful if you have another bot managing stream announcement roles. The role given can be a mention of a role, or the role name. Using a mention avoids some potential issues with attempting to find the role. **For 1.5** Discord will have you choose the role from a list of roles in the server. 

Setting this option overrides the notifyon option.

### notifyoff
This turns off the notification system globally, unpins the message, and unsets the notifyrole option. The role will not be deleted, and users who had it will retain the role in order to allow it to be toggled back on without needing users to re-add themselves. The role can be manually deleted in order to remove it from all users - the bot will remake it when notifications are turned back on.