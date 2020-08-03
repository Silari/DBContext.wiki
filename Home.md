Welcome to the DBContext wiki!

This page covers the usage of bots based on dbcontext, particularly the instance running as the PicartoWatch bot. Much of the following would apply to any instance of dbcontext, but their invite link and user name would of course differ.

# Inviting to Your Server
The bot can be invited to a server using the [invite link.](https://discordapp.com/oauth2/authorize?client_id=553335277704445953&scope=bot&permissions=268921920)

This is the standard Discord method of inviting bots to a server. It can only be done for a server to which you have the Manage Server privilege. The permissions it requires are: read and send messages, view message history, embed links, mention everyone, add reactions, use external emojis, manage messages, and manage roles. Many features are only used if certain options/commands are used, but the first three are required for the bots basic functionality.


# Basic Example of usage
Once the bot is in the server, you can set it to watch a stream with just 2 commands. The following example uses the twitch module, but piczel and picarto work the same. In the channel you want to use for your announcements, say the following commands:

`@PicartoWatch twitch channel`

`@PicartoWatch twitch add AngriestPat`

The channel command tells it what channel to put announcements in, and the add command tells it to add a new stream to announce. Once the stream comes online, the bot will send a message announcing it. The other pages on this wiki give more details on the available commands and options. 

# Notes on Documentation
Where a command asks for a \<ChannelMention\>, it means using the #channelname format such that it creates a clickable channel mention.

Where a command asks for a \<user\>, it means to specify a user using any of the following formats: A valid @Username mention, a username and discriminator combo in username#0000 format, or a discord user id snowflake (which are typically only viewable in developer mode).