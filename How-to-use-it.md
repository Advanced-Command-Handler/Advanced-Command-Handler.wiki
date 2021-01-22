# Installation

To install the command handler, install [`Node.js`](https://nodejs.org/en/) (in the latest LTS version) and then in a terminal run this command where you want your bot `npm install --save advanced-command-handler`.
After, you create your main file and adds this into it :

## Configuration

```js
const {CommandHandler} = require('advanced-command-handler');

CommandHandler.create({
	// Optionnals :
	commandsDir: 'name of the dir',
	eventsDir: 'name of the dir',
	prefixes: ['!', 'coolPrefix '], // Mentionning the bot is also a valid default prefix
	owners: ['Discord IDs'],
});

CommandHandler.launch({
	token: 'YOUR TOKEN GOES HERE',
	// Optionnal :
	clientOptions: {
		// Client Options, see Discord.js#ClientOptions
	},
});
```

> Note:
> You can see some more advanced examples in [this repo](https://github.com/Ayfri/advanced-command-handler-examples).
