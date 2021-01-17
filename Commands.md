# Commands
Here you can see and example of a command :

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

## Members
This presents the members of the `Command` class.

| Method                          | Description                                                                                                                                       | Returning Type        |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| `getMissingPermission(message)` | Returns the missing permissions.                                                                                                                  | `PermissionsString[]` |
| `getMissingTags(message)`       | Returns the missing tags.                                                                                                                         | `Tag[]`               |
| `isInRightChannel(message)`     | Returns `true` if the command has been executed in a channel present in the `channels` property (if present, otherwise `true`) otherwise `false`. | `Boolean`             |
