# 0.4 from 0.3 Changelog:
### GENERAL
* Add piczel.tv support.
* All modules support setting multiple options at once. Later options overwrite previous options if conflicting.
* Periodic saving of data ACTUALLY running.
* Minor internal code changes to better support context framework.
* Background tasks are now properly cancelled on exit, refactored task creation.
* Important messages are sent to any server which has registered a listening channel.
*  * Typically these are announcements of update rollouts, or possibly downtimes
### PICZEL MODULE - NEW
* Added. Commands are identical to picarto module, minor output differences.
### PICARTO MODULE
* Split into own module, instead of inline with discordbot code.
* Detail command now returns a message if a user was not provided.
* Now supports editing of announcement messages with current info, including if stream is offline
*  * Optionally, can delete the announcement when channel goes offline
### TWITCH MODULE
* Detail command now returns a message if a user was not provided.
* Now supports editing of announcement messages with current info, including if stream is offline
*  *  Optionally, can delete the announcement when channel goes offline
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
*  *  Administrators on the server will always have permission to use commands.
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