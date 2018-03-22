Welcome to the gamezip_powershell wiki!
# Goal : for saving game folder before fighting the boss!
# How : 
- put the gamezip.ps1 to the parent folder of  the want-to-zip folder
- change the params $folderName in the powershell file.
- execute it in powershell administrator mode.

# Note:
- include a version with input param for folder name
- while playing, just open powershell and execute this powershell file when you want to save.
- because i include this line : "Set-ExecutionPolicy -ExecutionPolicy Unrestricted" so maybe it showing red warning about changing the execution policy.