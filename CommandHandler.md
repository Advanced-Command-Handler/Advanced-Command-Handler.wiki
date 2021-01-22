The CommandHandler namespace contains some functions and variables that you can see here:

| Field                           | Description                                                                                        | Type                                    |
| ------------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------- |
| `create(options)`               | Creates the command handler, creates the [Client](#client-class).                                  | `CommandHandler`                        |
| `getPrefixFromMessage(message)` | Get the prefix from the message or null if not found.                                              | `string \| null`                        |
| `launch(options)`               | Launch the Command Handler by logging in the [Client](#client-class) and fetching Commands/Events. | `CommandHandler`                        |
| `setDefaultCommands()`          | Sets the default Commands, see [Default Commands](#defaults-commands).                             | `CommandHandler`                        |
| `setDefaultEvents()`            | Sets the default Events [Default Events](#defaults-events).                                        | `CommandHandler`                        |
| `client`                        | Represents the [Client](#client-class) of the bot.                                                 | `AdvancedClient extends Discord.Client` |
| `commands`                      | All the commands that have been found by the command handler at launch.                            | `Discord.Collection<String, Command>`   |
| `cooldowns`                     | The cooldowns of the bot mapped as `<UserID, cooldownInSeconds>`                                   | `Discord.Collection<SnowFlake, number>` |
| `prefixes`                      | Prefixes that you put in the `create` function.                                                    | `String[]`                              |
| `owners`                        | Owners that you put in the `create` function.                                                      | `SnowFlake[]`                           |
| `version`                       | The version of the handler (equivalent to `package.json` version).                                 | `string`                                |

> Note:
> I'm using a namespace because it simplifies places where you want to have all the functions/variables that the CommandHandler offers, without importing it in every command/event/other.

## CommandHandler events

The CommandHandler class is extending the `EventEmitter` class, which means that there are events that can be hooked.

| Event Name     | When Fired                                  |
| -------------- | ------------------------------------------- |
| `create`       | When creating the CommandHandler.           |
| `launch`       | When starting to launch the CommandHandler. |
| `loadEvents`   | When loading the events.                    |
| `loadCommands` | When loading the commands.                  |
| `launched`     | When the CommandHandler is started.         |
| `error`        | When a CommandHandlerError is thrown.       |
