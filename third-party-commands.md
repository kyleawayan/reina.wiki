## `reina install`
install third party command from third-party github repositories. github repositories have to have a certain structure, and developers are encouraged to put the "rei-" prefix in front of the title to signify an installable command.

i am not responsible for any harm caused by installing third-party commands. please make sure you check what you are installing.

`reina install https://github.com/kyleawayan/rei-hi`

## `reina uninstall`
uninstall a third party command. you need to restart reina after uninstalling since i need to find a way to clear [the previous json cache](https://github.com/kyleawayan/reina/blob/7eabb9cb7201c0a2ca7b020347c3394259c408d3/commands/uninstall.js#L14) dynamically.

use the optional `--with-deps` flag to delete the dependencies too. note that reina doesn't know what other packages may need dependencies so use this only if absolutely needed.

`reina uninstall rei-hi` `reina uninstall rei-hi --with-deps`

***

## publishing third-party commands
please check out the wiki page here.