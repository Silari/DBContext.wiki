# External Contexts
Currently there are 3 external contexts included with dbcontexts - picarto, twitch, and piczel. All three are meant to provide notifications when streams on those services come online. As such, they all share the same available commands and options, though the output is slightly different for each based on what info the API provides. Note that each is called and configured separately - they each have their own listening channel, list of streams to watch, options, etc. The channel can of course be set the same for all three, but they must each be setup individually. All three contexts are currently limited to 100 watched streams per server each.

# Available Commands for picarto, twitch, and piczel contexts
These require the context to be placed first, then the command, then any needed parameters. For example, "@PicartoWatch twitch add AngriestPat" would make the twitch context give a notification when the AngriestPat channel on Twitch.tv started streaming. Streams are tracked to see which new streams come online, and which are no longer online. A short delay, roughly 10 minutes, is needed for streams to be marked as offline to prevent spamming online notifications for streams which repeatedly restart.
## listen \<#channel\>
Sets the channel, using a mention, to use for the context - notifications of new streams and responses for certain commands will be put here. As such, certain commands will not work until a listen channel is set. If no channel is given, the channel it is used in will be used.
## stop
Removes the currently set listening channel, if one has been set. Note that in version 0.7 streams with an announcement channel set will still be announced! This will be fixed in 0.8.
## option \<option1\> \<option2\> ...
Sets one or more options, separated by spaces, for the context. Multiple options from the same group are allowed, but only the last will be preserved. If any of the given options are unknown, the response will list them. There are currently two option groups available:
### Message Type
One of 'default', 'noprev', 'simple'
**default** is the standard embedded message - this typically includes the streamers avatar, a preview of the stream provided by the API, the number of viewers, channel description, and some other information as provided by the API - exact details differ between the three.
**noprev** is similar to the default option, but the stream preview is not included, which leads to a smaller embed which may be preferable.
**simple** is a short text message with the streamer name and a link to watch the streamer with embedding disabled.
### Message Edits
One of 'edit', 'delete', 'static'
**edit** is the default option and updates the notification to update changes in the stream, such as viewer counts, game played, multistream status, etc. Once the stream has been offline for roughly 10 minutes (to ensure the stream is not just temporarily disrupted) the message is edited to say the user is no longer online, and no further edits are made.
**delete** is the same as edit, except that after the streamer is offline the message is deleted. 
**static** messages are not edited or deleted in any way.
## list
This will output the listen channel, all watched streams (this may be quite large!), as well as the currently set options. If the last update check for the context failed, it will be noted at the end of the message.
## add \<streamname\> (\<#channel\>)
Adds a single stream to the list of watched streams. The API is used to verify that the stream exists, and to correct case. Attempting to add 'angriestpat' to the twitch context will correct the channel name to 'AngriestPat', since some uses of the API and Python are case sensitive. If the API says the stream does not exist, the bot will not add the stream and return an error message. Additionally, if the stream is currently online it will be immediately announced.

If a channel is given, using a mention, the stream announcement will be sent to that channel instead of the one specified by #listen.
## addmult \<streamname1\> \<streamname2\> ...
Similar to add, but will attempt to add multiple streams, separated by spaces. Any trailing commas are automatically removed, to facilitate easily re-adding all channels given by the list command. A list of all successful additions and a list of failed additions will be in the response, if any.

If a channel is mentioned anywhere in the list, than the stream announcement for each channel will be sent to that channel instead of the one specified by #listen. Note that using multiple channel mentions will set all streams to use the FIRST mentioned channel.
## remove \<channel\>
Removes a stream from the list of watched streams. Note that this is case sensitive. The proper case can be seen by using the list command if needed.
## removemult \<streamname1\> \<streamname2\> ... 
### _New in 0.5_ 
Similar to remove, but will attempt to remove multiple streams, separated by spaces. A list of all successful removals and a list of failed removals will be in the response, if any.
## detail \<streamname\>
Provides a notification of a streams status similar to the default type online notification. The given information may be slightly different, typically more detailed, due to the API command involved. This message is always static and not edited by the bot.
## help
Provides help for the context. Using help <command> may provide additional help for the given command.