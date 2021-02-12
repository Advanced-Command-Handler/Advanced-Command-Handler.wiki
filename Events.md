Events in the directory `eventsDir` (set with `CommandHandler.create`) are automatically loaded, you can see an example of how to create an Event here :
```js
const {Event} = require('advanced-command-handler');
module.exports = new Event(
	{
		name: '',
		//optionnal :
		once: true,
	},
	async (handler, ...EventArguments) => {
		// Your code goes here.
	}
);
```
The property `name` should be equal to the discord.js event you want to use, like `message`.

### [Documentation](https://advanced-command-handler.github.io/docs/classes/event.html)