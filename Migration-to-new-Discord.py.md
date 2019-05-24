# Issues to resolve to migrate to Discord.py 1.0+
Snowflakes are now int instead of str. pwcontext will need to be converted for stored server and channel ids - DONE. New ones should be saved properly automatically. Need to check for any needed converts from int->string for printing

server is now guild. Any instance of <class>.server will need to be changed. done

editing and deleting messages is done with the Message instance of that message. May be easier for that at least. fetching the message was moved to abc.Messageable.fetch_message(id) - done

Message.embeds is now a list of Embed objects instead of dict objects. Need to redo message editing and how they update the embed. - done

client.is_closed() instead of just is_closed - DONE

client.guilds is now a list instead of a dict view. Might use that some places. Guild.channels was also changed, think that's used in a couple places. - Neither found at all, done

sending a message is now done via a channel instance with channel.send(msg,embed=Embed) - DONE

Client.run() has new reconnect keyword - defaults to True, which we want. Should be significantly better at reconnecting. - Done

