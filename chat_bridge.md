Broadcasts with the other servers players messages and other infos.

It can also broadcast with discord using the `discord_ext` plugin.

Note: to get the discord broadcasting to work, this plugin must be loaded after `discord_ext`!
To assert that happened, type `!!plugin list` in-game, the `discord_ext` plugin must be before `chat_bridge`.

If the order is different you can simply reload the chat_bridge plugin by typing `!!plugin reload chat_bridge`.

## Usage

```
!!connect <server_name>
```

Connects the server where you sent the command with the other specified.

Note that the other server must also be handled by Conduit and have `chat_bridge` plugin loaded!

```
!!disconnect <server_name`
```

Disconnects the server where you sent the commands with the other specified.