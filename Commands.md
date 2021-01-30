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
		cooldown: 10,
	},
	async (handler, message, args) => {
		// Your code goes here.
	}
);
```

> Note:
> Command function car get any argument you put with a custom message event.

**You have to put the command into a category folder into your commands folder like in the example.**

### [Documentation](https://ayfri.github.io/Advanced-Command-Handler/classes/classes_command.command.html)