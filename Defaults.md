## Defaults Events

There is for now only one Default Event which is the `message` event.
To use it, simply use the `setDefaultEvents` function in the [CommandHandler Namespace](#commandhandler-namespace).

## Defaults Commands

There is for now only one default Command which is the `ping` command.
To use it, simply use the `setDefaultCommands` function in the [CommandHandler Namespace](#commandhandler-namespace).

## Example
```js
const {CommandHandler} = require('advanced-command-handler');

CommandHandler
.create({
	eventsDir: 'events',
	commandsDir: 'commands',
	prefixes: ['!'],
})
.setDefaultEvents()
.setDefaultCommands()
.launch({
	token: 'token goes here',
});
```