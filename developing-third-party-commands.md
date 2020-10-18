# developing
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

# publishing
to publish your own commands, you need to follow the specific github structure. we will continue with the previous example.

## gathering the files
you will need two files:
- the main command file (`hi.js`)
- an init json file for command info (`init.json`)

the `init.json` file gives info to reina's command downloader. the file name has to be `init.json`. here is an example `init.json` file for our "hi" command:

```
{
  "name": "rei-hi",
  "filename": "hi.js",
  "dependencies": [
    "uuid",
    "random-words"
  ]
}
```

### required fields for the `init.json`
- `name`: the name of your command. please use filename friendly names (no spaces, weird symbols, etc.)
- `filename`: the filename of your `.js` file that you will be using. so for our "hi" command, it would be `hi.js`.
- `dependencies`: any additional dependencies needed for your command. so for our "hi" command, we need `uuid` and `random-words`.

if no additional dependencies are needed, leave it blank:

```
  "dependencies": [
    ""
  ]
``` 

## setting up the github repo
to start, it's recommended to put the "rei-" prefix on your repository title. for example, `rei-ping`. there is no need to create a .gitignore or readme, but it's recommended to put a readme to describe your command or any additional installation instructions if needed. if you'd like, you can add the [reina-command](https://github.com/topics/reina-command) topic to your repository too!

and then that's it! you can now install your command straight to reina by running `rei install <your github link>`!

here's an example [github repository](https://github.com/kyleawayan/rei-hi).