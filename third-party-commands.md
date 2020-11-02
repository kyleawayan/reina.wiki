## `reina install`
install third party command from third-party github repositories. github repositories have to have a certain structure, and developers are encouraged to put the "rei-" prefix in front of the title to signify an installable command.

i am not responsible for any harm caused by installing third-party commands. please make sure you check what you are installing.

`reina install https://github.com/kyleawayan/rei-hi`

## `reina uninstall`
uninstall a third party command. you need to restart reina after uninstalling because [clearing the require cache](https://github.com/kyleawayan/reina/blob/v0.3.5/commands/uninstall.js#L16) doesn't work for some reason.

use the optional `--with-deps` flag to delete the dependencies too. note that reina doesn't know what other commands may need dependencies so use this only if absolutely needed.

`reina uninstall rei-hi` `reina uninstall rei-hi --with-deps`

***

## publishing third-party commands
please check out the wiki page here.