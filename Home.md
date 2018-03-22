Welcome to the gamezip_powershell wiki!
# Goal : for saving game folder before fighting the boss!
# How : 
- put the gamezip.ps1 to the parent folder of  the want-to-zip folder
- change the params $folderName in the powershell file.
- execute it in powershell administrator mode.
Sample : 
- want to save darksoul3 save game in location "My document\darksoul3", just put the gamezip.ps1 in "My document" folder
- open the ps1 file, change the $folderName to 
* * $folderName = "darksoul3"
- run the ps1 when you want to save. No need to edit it after the first time


# Note:
- include a version with input param for folder name
- while playing, just open powershell and execute this powershell file when you want to save.
- because i include this line : "Set-ExecutionPolicy -ExecutionPolicy Unrestricted" so maybe it showing red warning about changing the execution policy.