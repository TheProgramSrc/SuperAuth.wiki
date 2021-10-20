# Chat
Actions related to the chat
## msg
Description: Send messages to your users!
Usage: `msg:{MESSAGE}`
Variables:
- `MESSAGE`: The message you want to send to the user. The message may contain color codes.

## cmd
Description: Need to execute a command as the player? Such as /kit or /spawn? Use this action!
Usage: `cmd:{COMMAND}`
Variables:
- `COMMAND`: The command to be executed. Make sure to not include the slash "/", i.e. `spawn`, `kit nooby`, etc.

## console
Description: Execute commands from the console!
Usage: `console:{COMMAND}`
Variables:
- `COMMAND`: The command to be executed. Make sure to not include the slash "/", i.e. `say Hello, World!`, `sauth reload`, etc.

# Teletransportation
Actions related to teletransportaition.

## teleport
Description: Move your users around the worlds without extra plugins with commands and events.
Usage: `teleport:{WORLD};{X};{Y};{Z};{YAW};{PITCH}`
Variables:
- `WORLD`: The destination world
- `X`: The x-coordinate.
- `Y`: The y-coordinate.
- `Z`: The z-coordinate.
- `YAW`: The absolute rotation on the x-plane, in degrees.
- `PITCH`: The absolute rotation on the y-plane, in degrees.
More info in the [SpigotMC JavaDocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Location.html#%3Cinit%3E(org.bukkit.World,double,double,double,float,float))

## server
Description: Send your users to another servers!
Requirements: BungeeCord Instance Configured
Usage: `server:{SERVER_NAME}`
Variables:
- `{SERVER_NAME}`: The identifier of the server. You can find the identifiers in the `config.yml` file in your bungeecord instance.

## lastlocation
Description: Do you need to first send the users to the spawn and then back tho their last location? Use this action!
Usage: `lastlocation:{EVENT}`
Variables:
- `EVENT`: This can be `register` or `back`. 
Arguments:
- `register`: Register the user last location. (MAKE SURE TO RUN BEFORE THE `back` EVENT) 
- `back`: Sends the user to the registered location if any. (MAKE SURE TO FIRST RUN THE `register` EVENT)

> If you have essentials and the setting `spawn-on-join` enabled, make sure to disable it or the `lastlocation` action won't work.

# Others
Those extensions doesn't have a specific category

## wait
Description: Wait a certain amount of seconds before executing another action
Usage: `wait:{SECONDS}`
Variables:
- `SECONDS`: The amount of seconds to wait before executing another action.

## External Actions
This actions are provided by external plugins. If you want your action to be added create a ticket in [our discord](https://go.theprogramsrc.xyz/discord)