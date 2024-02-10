Since Windows requires admin permissions to symlink folders, we haven't included this feature in OpenSteamClient.
Instead, you can follow these instructions:
1. Open cmd as admin (you must use cmd, powershell will not work!)
2. Fill out the following command and run it `mklink /d "<OpenSteamClient install path>/steamapps" "<ValveSteam install path>/steamapps"` (replace the content in the <> brackets with the correct path and then remove the brackets)

You should now have the library folders linked together! The `libraryfolders.vdf` file will also be automatically linked when OpenSteamClient detects these steps have been done.