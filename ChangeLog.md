# 1.5 Changelog:
### GENERAL
* Updated to discord.py v2.4.0
* This brings a lot of changes, most notably converting all available commands to slash commands. They work identically to the existing commands, except instead of prefacing the command with @PicartoWatch, you would type /<command> <parameters>. The discord app will assist with filling in parameters and provide descriptions of the commands and parameters.
* If the notifyon command is set in the manage context, announcements will have buttons for users to add/remove the role on themselves. These won't appear if the notifyrole option is active, as the bot doesn't manage that role.
# 1.4 Changelog:
### GENERAL
* Updated for discord.py v1.7.3
* Added notifyrole option to manage context, which changes what role is notified when streams are announced. This is useful in case you have another bot to manage roles for your server.
# 1.3 Changelog:
### GENERAL
* Updated for discord.py v1.5.1
  * This changes quite a few things in the back end due to Discord fundamentally changing how bots work.
    * Fix notify system breakage due to API changes.
* detail and add commands will no longer attempt API calls if the API is down - instead returns a message stating it is down and to retry later.
* Unknown commands once again prompt a message from the bot instead of being silently ignored.
* Deleted announcement messages are now removed from the cache and SavedMSG - this allows them to be immediately re-announced and stops the bot from trying to edit them anymore.
* Resolved issue where old announcement messages were not removed from list of announced streams if the channel or message were not found.
* APIs are marked as down immediately on starting the bot - this should be updated by the initial check before the bot is even fully connected to Discord. If not, the API is almost certainly down even if it hasn't hit the timeout yet, so commands will give the proper API down message. Loading data successfully will also mark the API as up (since it meant the API was up recently).
* Fixed help still showing 'listen' command - was changed to 'channel'.
* Fixed missing character in help messages.
### PICARTO
* Corrected issue that did not remove the parent stream from the list of multi-stream partners.
### TWITCH
* Twitch module now grabs the user record for any streams that come online, which is preserved across update checks. This gives us a bit more information for their embeds: user avatar and total viewers are now part of simple and default announcement embeds, making them very similar to picarto/piczel embeds. Detail embeds from the detail command are unchanged.
### BACKEND
* Embed image is now removed without transforming to dict thanks to that being added to discord.py.
* Changed deprecated fetch_offline_members parameter to Client to chunk_guilds_at_startup.
* Fixed error when iterating over SavedMSG due to modifying the list mid-loop.
* savedata no longer returns False if no data to save; instead return is optional.
* savedata now saves ALL records instead of only those being watched. - since we record stream start time for Picarto, and grab some additional info when Twitch streams come online, we want to ensure they are all always saved so we don't lose that information. Since those files are only created when the bot goes offline, and are deleted once it comes online again, the minimal extra space used is meaningless.
* loaddata type updated - only one dict.
* Change to how acallapi checks for an HTML document return - mostly used to see if piczel is in maintenance mode.
* API down logging now includes date and time of the occurrence.
* Embed creation is no longer passed a snowflake, as it's no longer needed. Instead it's only a bool to determine if the stream time is shown.
* removemsg and updatemsg refactored to remove unneeded code to determine stream length, since a StreamRecord will always record that. 
* updatemsg delays embed creation until needed, to save time if no announcements need to be edited.
# 1.2 Changelog:
### BACKEND
* Added custom message cache and disabled discord.py's. This saves RAM and ensures the messages we use are cached.
* Added rmmsg and updated setmsgid to handle added/removing SavedMSG and the cache.
* Added savednames async generator to iterate over all unique stream names with a saved message ID. 
  * Used by updatewrapper to find SavedMSGs to verify.
* Added savedids async generator to iterate over all saved message IDs, optionally only those for the given stream name.
  * Used in removemsg and updatemsg to find the oldest ID for a stream.
### HOTFIX
* Fixed an issue with adding offline streams in Piczel due to not updating a function reference.
# 1.1 Changelog:
### GENERAL
* manage modules check, add, and remove commands will now accept usernames in mention, username#0000, or user id format.
* Messages in the temp offline state are edited to match the fully offline state: 'Stream lasted'
* Fixes to the notify system
  * Bot will warn if it isn't able to assign the notify role due to position.
  * notifyon command will remake the message if it isn't found.
* Channels are now validated before being set to avoid a potential exploit.
### PICZEL
* Piczel previews were fixed to actually work - previously they were static images that did not reflect the stream.
* Piczel output changed slightly to match Picarto
### BACKEND
* Added StreamRecord and subclasses to handle differences between the API and save significant RAM.
* Refactored updatemsg to return early if update isn't needed. Corrected bug where it would quit early instead of skipping
 to the next server.
* Lots of fixes for style and general cleanup of code. Documentation added to most functions.
* Added restart command, which saves tempdata same as quit.
* detailembed for all contexts now uses streammsg instead of it's own message.
### HOTFIX
* manage no longer makes the notify role mentionable, permanently or temporarily, since Discord fixed the bug preventing it from mentioning roles despite having permission to do so.
* Timeouts for API calls were reduced from 60 to 30 seconds. This has improved the error handling, and usually ensures that the bot responds to commands before the typing indicator disappears.
# 1.0 Changelog:
FULL RELEASE WOO

New updates should come a bit more quickly and be smaller in scope, now that I have most of the breaking changes stuff out of the way.
### GENERAL
* Added notifyon and notifyoff commands to manage, which manages a role that gets notified when streams come online.
* Removed 'add' command, renamed 'addmult' to 'add', as there was no benefit to having separate commands.
  * add will announce up to one live stream, same as the old add command.
* Removed 'remove' command, renamed 'removemult' to 'remove', as there was no benefit to having separate commands.
* Changed 'listen' command to 'channel'
* The role to allow bot management had it's name changed to 'StreamManage', to avoid a Discord bug that causes issues if a role shares a name with a user (it often mentions the wrong one). The old role name will still work for a short while as a stopgap until people have a chance to fix it. The manage module will create a new role with the new name when used, so anyone with the old role should be able to 'manage add' themselves and the bot will give them the new one.
* Added 'perms' command to the manage module, checks if bot has the needed permissions to run.
* Added 'setupchan' command to the manage module, sets permissions on the given channel to be read only for @everyone, and adds an override for send messages to the bot, and the StreamManage role. 
* Messages are now marked as offline immediately via editing the content.
  * After the normal delay, the message and embed will be edited same as previous versions.
  * If the stream comes back online before the timeout, the message will be edited to the normal online announcement.
* If stream API is down, messages are edited (if enabled) after 5 mins with this info.
  * Logs are also made at this point to help debugging.
  * Once the stream is back up, normal message editing will resume.
* Bot now also listens to anyone possessing the Manage Server permission, which is the permission required to invite the bot to the server.
### Twitch
* 'options help' no longer lists adult options on twitch - the API does not provide that info, and thus streams are always assume to be non-adult.
### BACKEND IMPROVEMENTS
* add command moved to separate function outside handler, may move more as needed
  * add command now uses the agetchanneloffline function instead. Mostly this is an alias for the agetchannel, but for twitch uses a different API call that works whether or not the stream is online.
* Added regular and nickname mention check to on_command.
* Removed Client reference from modules. A limited version is instead passed.
* twitchclass and apitoken modified to use OAuth, as it's now required for that API.
* announcement editing always unsupresses embeds.
* basecontext + child classes track how many of the last updates have failed.
* Update task for stream modules reworked; less work is done on streams no one is watching.
* Additionally, update task now depends on real time since last update for streams, instead of counting # of API updates since last update.
  *  This means messages should all update immediately after the API resumes after a long down time.
* Added additional error logging to the message handler.
* Modules now have a mechanism for saving temporary data, used when restarting the bot via the quit command.
### HOTFIX - 
* Fixed exception handlers using Discord.Forbidden instead of discord.Forbidden
* Fixed errors in help text: devinvite instead of invite, and two '/n' that were missing the 'n'
# 0.9 from 0.8 Changelog:
### GENERAL
* Added resume command - resumes announcements after stop command.
  * stop command no longer unsets the announcement channel.
* Added new adult options - showadult (default, show all adults streams), hideadult (adult streams never have a preview), and no adult (adult streams are not announced, hides preview if already announced).
* Added timestamp to picarto/piczel/twitch thumbnail URLs to avoid Discord's overly long caching.
* Added new option - clear. Removes all set options (except announce channel).
* Added streamoption command. Allows setting any option on a per stream basis, rather than server wide. Can also set announcement channel for the stream.
  * This command was technically in the previous release, but unfinished and broken. The command is now finished and works properly.
* Changed removemult command to allow a trailing ',' same as addmult does.
* Stream length times are more accurate in cases of API/bot downtime; uses API info to get the length of a stream.
  * Limited use on Picarto due to API constraints - stream length isn't given when checking online streams, only the detailed channel info (which is only used by detailannounce). If this data is added later, the bot will automatically use it.
* Added stream length time to picarto/piczel/twitch detail announce, rearranged order of items.
* Added follower count to piczel detailed announce.
* Bot will check if it lacks permission to send messages to the listen channel, and add the issue to it's response to the command.
  * Note that if the listen channel is where the command was sent, the reply will fail due to the issue.
  * There is already a PM sent to the user if that is the case.
* Fixed bug in announce command that caused it to count all live streams instead of just non-announced ones.
announce and help commands will now include a message if the last API update failed.
* Fixed and updated help commands, rewrote some to add details/clarity. 
* API reads will return None if the API call timed out, allowing for more detailed error messages.
  * Currently, detailannounce will explicitly state if the API call timed out.
* API reads will return 0 if the API returns a Not Found error.
  * Currently, add and detailannounce will explicitly state if the requested stream was not found.
announce handles Forbidden errors when sending the announcement.
* Added missing help description for manage create command.
* Fixed add command always stating the message channel was being used for announcements even when mentioning a channel.
* Fixed listen always using the message channel as the listen target, even when mentioning a channel.
* Fix for removemsg when 'image' wasn't in the embed
* Added check for HTML response to JSON decode error in basecontext.
* Removed changelog, removed 'help versions' command. 'help' and 'help changelog' now links to the online changelog.
### Twitch
* Fixed issue with Twitch API when gameid is set to an empty string.
### BACKEND IMPROVEMENTS
* Moved check in add for too many streams to first test.
* streamtime only uses a duration instance to calculate time instead of a Discord snowflake.
* Added getrectime to basecontext, picarto, twitch, and piczel classes. Uses API info to get the length of a stream. Limited use on Picarto due to API constraints.
* streammsg now uses the longer of getrectime and the message snowflake when determining stream length.
* Fixed basecontext embed functions not having 'snowflake' parameter.
* basecontext uses getmsgid to retrieve saved messages in all locations.
* Remove trailing period from streamtime short response.
# 0.8 from 0.7 Changelog:
### GENERAL
* Added adult/noadult option. Will hide streams that are marked as adult, if the API supports it.
  * Please note that this is based on the streamer setting that option appropriately, and that previews may be cached from non-safe periods both on the API and user side.
  * Do not rely on this option to perfectly shield your users from potentially NSFW content.
  * list command will state if adult streams are enabled or not.
* 'manage check' command now explicitly lists if members are a bot: bots never have permission to address the bot.
* 'manage create <channelmention>' command added - will create the bot role if necessary, and then add a permission override for the given channel for read + send messages.
* stop command now unsets announcement channel and prevents new announcements from being made, even if they have an overridden announcement channel.
  * Using listen will start announcements again. Old announcements will still be edited/removed when applicable.
  * list command will state if the stop command is currently active.
* list command now shows channel overrides when present.
* announce command will cause the bot to announce any live streams that have not been announced.
* calling the help module with a context name will pass the help command to that module.
* Fixed an error in basecontext that prevented help from working.
* twitch streams now handle not having a game id set.
* 'streamoption <streamname> <option>' command added, which sets an option only for the given stream.
### PICZEL
* Modified code for API change to avatar url location
### BACKEND IMPROVEMENTS
* getoption added to APIContext, which handles reading options on a per stream, per context, global, and default basis automatically.
* setstreamoption added to APIContext, which sets stream based override options.
* NotFound errors when updating/removing announcement messages are now handled properly; the saved message id is removed.
* getglobal function added to module+class based contexts when added.
  * Allows retrieving globally set values for options, as well as default values.
  * Default values currently working, setting global values not yet added.
* Some functions in APIContext now raise NotImplementedError, as they must be overridden.
* basecontext announce function now uses the same code for single and normal announcements.
# 0.7 from 0.6 Changelog:
### GENERAL
* Added stream length to edited announcement messages.
* listen command changed to allow mentioning a channel to make it the announcement channel. If none given, it is still the channel the command was given in.
* add command now allows mentioning a channel after the stream name to make that stream announce in the mentioned channel, rather than the default listen channel.
* addmult also now allows mentioning a channel to set a channel override for all the channels given. It can be anywhere in the command.
* addmult now strips a trailing comma from channel names if present, to allow for copy/pasting the output of the list command without modification.
* remove and removemult commands now deletes/stops editing current announcement for the deleted stream.
* Fixed an issue where streams were marked as offline before the proper wait time.
* Quitting using the debug quit command now exits with status code 42, to allow for checking of intentional stoppage.
  * Bot exit due to other reasons (SIGINT/SIGTERM/etc) is handled better, but still needs work.
* API based modules now track if the last API update succeeded. Failure will be noted in the list command.
### BACKEND IMPROVEMENTS
* API modules all share a ClientSession instance.
* API calls have more stringent timeouts for server responses.
* Added acallapi, async function to get the given URL, with optional headers. This is used to centralize API handling.
  * All API calls in APIContext, Picartoclass, Piczelclass, and Twitchclass use acallapi now.
* Added resolvechannel to APIContext, which determines what channel to send a message to based on server, channel overrides, and eventually global settings.  
* updateparsed added to APIContext, used by Picarto+Piczel. Twitch still overrides.
* agetchannel added to APIContext, and result modified by subclasses as necessary.
* Number of updates before declaring a stream offline moved to variable, as it's used in multiple places now.
* removemsg in APIContext now accepts a list of servers to remove from
* Bot no longer attempts to split message until all checks are true - very minor optimization.
# 0.6 from 0.5 Changelog:
### GENERAL
* Data saving made more robust, and most errors should be found before attempting to save data.
* Activity is re-set when resuming connection.
* list command for all modules links to the set announcement channel, instead of just saying the name.
* API based modules rewritten to be classes, inheriting from a common basecontext class.
* basecontext caches record IDs to avoid needing multiple calls.
* basecontext handles attempting announcement in a server it is not a member of.
* basecontext handles attempting editing announcement when no announcement was saved.
* basecontext uses more specific exceptions for error catching, to avoid hiding unexpected errors.
* Closing the bot is handled more gracefully.
* Twitch module now properly uses aiohttp for all connections.
* Added a small purpose-built module for one server to handle unwanted role changes.'''
# 0.5 from 0.4 Changelog:
### GENERAL
* Updated for discord.py current version: 1.1.1.
  * This should make the bot considerably more reliable in case of internet or server outages.
* Link to online version of help on the github page added.
* Added removemult command - removes multiple streams, separated by space, same as addmult.
* Bot nows shows the typing status while responding to commands.
* Updated API parsing to handle 0-byte returns. Update will be skipped for that cycle.
  * Both picarto and piczel were updated. Twitch has not due to differences in the API.
* Changed internal handling of module data - no longer passed to the handler.
* Fixed list command for all modules not checking if server options exist.
* Fixed addmult command for all modules failing if channel was already added.
* Changed data storage name to dbcontexts.bin.
### MANAGE MODULE - NEW
* Added. Allows for easier managing of roles allowing bot usage. Requires Manage Roles permission!'''
# 0.4 from 0.3 Changelog:
### GENERAL
* Add piczel.tv support.
* All modules support setting multiple options at once. Later options overwrite previous options if conflicting.
* Periodic saving of data ACTUALLY running.
* Minor internal code changes to better support context framework.
* Background tasks are now properly cancelled on exit, refactored task creation.
* Important messages are sent to any server which has registered a listening channel.
  * Typically these are announcements of update rollouts, or possibly downtimes
### PICZEL MODULE - NEW
* Added. Commands are identical to picarto module, minor output differences.
### PICARTO MODULE
* Split into own module, instead of inline with discordbot code.
* Detail command now returns a message if a user was not provided.
* Now supports editing of announcement messages with current info, including if stream is offline
  * Optionally, can delete the announcement when channel goes offline
### TWITCH MODULE
* Detail command now returns a message if a user was not provided.
* Now supports editing of announcement messages with current info, including if stream is offline
  *  Optionally, can delete the announcement when channel goes offline
# 0.3 from 0.2 Changelog:
### GENERAL
* Added Twitch.tv stream support.
* context data is now merged onto default data rather than replacing it entirely.
* Context data now saves regularly, as well as at shutdown.
* Bot now shows a Playing message with the command for help.
### PICARTO MODULE
* Add commands now verify stream names during adding. Avoids issues with mismatched capitalizations/misspellings.
* Added option for how announcements are displayed - default, no preview (noprev), and simple.
* List command now shows currently online streams in bold.
* Added addmult command to add multiple streams at once.
* Refactor update thread to catch errors and resume updates afterwards.
* Refactor help to show when help command OR no command.
### TWITCH MODULE
* Added. Commands are identical to picarto module, minor output differences.
# 0.2 from 0.1 Changelog:
### GENERAL
* Change trigger to be an @mention
* Bot now ignores all bot users.
* Users with a Role named <Bot Discord Name> have permission to use bot commands.
  *  Administrators on the server will always have permission to use commands.
* Removed some debug stuff.
* Added code to hopefully save data if process is SIGTERMd. Periodic saves coming soon.
### PICARTO MODULE
* Added limit of 100 listens per server.
* Changed announce method to a media-rich embed with channel avatar and preview.
* Added 'detail' command which responds with announce-style window with more info.
* Adding a watched channel will announce that channel immediately if online.
* Updated help to current functionality.
* Changed Request module to aiohttp to avoid blocking.
* Small refactor on update thread to not run an unneeded final update when shutting down.
### HELP MODULE
* Added version and changelog commands.
# 0.1 Changelog:
* Initial Version.