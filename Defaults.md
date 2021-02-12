## Defaults Events

There is for now only one Default Event which is the `message` event.
To use it, simply execute the [`setDefaultEvents`](https://advanced-command-handler.github.io/docs/modules/commandhandler.html#setdefaultevents) function from the CommandHandler Namespace.

## Defaults Commands

There is for now only one default Command which is the `ping` command.
To use it, simply execute the [`setDefaultCommands`](https://advanced-command-handler.github.io/docs/modules/commandhandler.html#setdefaultcommands) function from the CommandHandler Namespace.


#### ⚠️Both must be executed after the `create` function.⚠️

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