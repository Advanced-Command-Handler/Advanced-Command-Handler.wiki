The BetterEmbed class is a class from the [`discord.js-better-embed`](https://www.npmjs.com/package/discord.js-better-embed) library that I've made, you can see the code [here](https://github.com/Advanced-Command-Handler/Discord.js-Better-Embed).

It has these fields: 
| Name             | Description                                                            |
| ---------------- | ---------------------------------------------------------------------- |
| `checkSize()`    | Check the size of the Embed and throw an error if a field is too long. |
| `cutIfTooLong()` | Check the size of the Embed and cut the fields that are too long.      |

This is a class for creating Embed Object, but a bit simpler like this :

```js
// MessageEmbed:
const {MessageEmbed} = require('discord.js');
const embed = new MessageEmbed();
embed.setImage('url');
embed.setAuthor('name', 'icon_url');
embed.setTimestamp();
embed.setFooter(client.user.username, client.user.displayAvatarURL());

// Cutting the text if too long:
embed.setDescription(embed.description.slice(0, 2048));

// BetterEmbed:
const {BetterEmbed} = require('advanced-command-handler');
const embed = BetterEmbed.fromTemplate('basic', {
	image: 'url',
	author: {
		name: 'name',
		icon_url: 'icon_url',
	},
});

embed.cutIfTooLong();
```
## Using templates

Templates are a good way of automating and simplifying your code.
You can use them like this:
```js
BetterEmbed.templates.funny = {
	title: '${client.user.username} says that you are funny !',
    ...BetterEmbed.templates.color, // Adding the default 'color' template
};

const embed = BetterEmbed.fromTemplate('funny', {client: message.client});
message.channel.send(embed);
```

This can simplify your embeds declarations and let you have more automation.
Like if you use the `color` templates in your templates, if you change the template, every embeds will have a different color without changing anything to them!
So feel free to add as many templates as you need.
