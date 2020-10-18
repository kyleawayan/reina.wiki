reina uses a dynamic command handler, so it's very easy to make your own commands. you can do so by creating a module in a folder called `custom`. you may need to create this folder if you haven't used the in-built command downloader.

lets make a command that prints a random uuid and puts a random word at the end. make a file called `hi.js` in the `custom` folder:
```
// hi.js
const { v4: uuidv4 } = require("uuid");
var randomWords = require("random-words");

module.exports = {
  name: "hi",
  description: "hi",

  execute(message, args) {
    message.channel.send(uuidv4() + randomWords());
  },
};
```

then, you can run reina in debug mode by using `npm run dev`. this will restart reina whenever a file is changed using nodemon. run the "hi" command by running `rei hi` in discord.

![example discord screenshot](https://kylan.s3-us-west-1.amazonaws.com/projects/example1.png)

please refer to the [discord.js documentation](https://discord.js.org/#/docs/main/stable/general/welcome) for additional info on developing commands.

note that it is not recommended to use the command downloader in debug mode as a change in files can cause nodemon to restart, breaking the installation process.

if you would like to publish your command for others to download, refer to [this wiki page](https://github.com/kyleawayan/reina/wiki/publishing-third-party-commands)