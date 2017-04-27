### Install:
##### *[Update From old version]*
* run "uninstall.bat" to unregister the old dll.
* (optional) restart_explorer.bat, sometimes explorer didn't release the dll before restart it.
* Download [latest release](https://github.com/kkguo/apkshellext/releases), extract new dll and bat files, overwrite the old files.
* run install.bat

##### *[Fresh install]*
* Google is always your friend.
* Download latest .net framework from [Microsoft](http://www.microsoft.com/en-US/download/details.aspx?id=48130) if you don't have it.
* Download [latest release](https://github.com/kkguo/apkshellext/releases)
* Extract the package and execute install.bat, UAC window may pop up, That is for registry writing.
* If your UAC is not pop-up, and you are not admin, Try again with "run as Administrator"
* You should see icons now, or do a refresh.
* Please note you cannot remove the folder where the dll located while it's in use, so place it to a good place.


### Uninstall:
* Execute uninstall.bat
* Delete the dll, done!! (You may need run restart_explorer.bat before you can delete the dll file.)