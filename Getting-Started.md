# Getting Started
The first thing you do when making a bot, well you obviously have to [create a bot](https://discordapp.com/developers/applications/new). After creating your application you have to press `Bot` on the left and after, press `Add Bot`
### Note: You are expected to have at least some javascript and discord.js knowledge if you're creating a discord.js bot.
## Cloning the repository
Open your folder in VSCode (or the editor of your preference) and in a PowerShell terminal run:
```
$ git clone https://github.com/Irian3x3/bot-template.git
```
#### Now you should see all of the files (except the ones in [.gitignore](https://github.com/Irian3x3/bot-template/blob/master/.gitignore))
## Setting up your cloned repository
- Go into your `config.json` file and add your token & prefix.
- And remember to install discord.js:
```
$ npm i discord.js
```
## Example of a command:
```js
module.exports = {
  name: "some-name",
  description: "My new awesome command!"
  aliases: ["awesome-command", "hello-world"],
  execute(message, args, client) {
   message.channel.send("Hello world")
 }
}
```
### Remember commands should be inside the commands folder and should be javascript files