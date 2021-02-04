Here you can see an example of a command:

```js
const {Command} = require('advanced-command-handler');
module.exports = new Command(
	{
		name: '',
		description: '',
		// Optionnals :
		usage: '',
		category: '',
		tags: [],
		aliases: [],
		userPermissions: [],
		clientPermissions: [],
		channels: [],
		cooldown: 0,
	},
	async (handler, message, args) => {
		// Your code goes here.
	}
);
```

Complete example:
```js
const {Command, Tag} = require('advanced-command-handler');
module.exports = new Command(
	{
		name: 'kick',
		description: 'Kicks the person you want.',
		// Optionnals :
		usage: 'kick <user> [reason]',
		category: 'moderation',
		tags: [Tags.guildOnly],
		aliases: ['k', 'eject'],
		userPermissions: ['KICK_MEMBERS'],
		clientPermissions: ['KICK_MEMBERS'],
		cooldown: 10,
	},
	async (handler, message, args) => {
		// Code goes here.
	}
);

> Note:
> Command function car get any argument you put with a custom message event.

**You have to put the command into a category folder into your commands folder like in the example.**

### [Documentation](https://advanced-command-handler.github.io/Advanced-Command-Handler/classes/classes_command.command.html)