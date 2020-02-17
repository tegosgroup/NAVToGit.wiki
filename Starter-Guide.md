### Prerequisites
You must have installed:
- Powershell
- [Git](https://git-scm.com/)
- A working Microsoft Dynamics NAV / Business Central installation (Vers.: 6.0 - 14.0)

### Step 1 - Installing the script
The easiest way to install the script is by using our following install script.
This will download the latest release of the NAVToGit script and install it into your Powershell user modules directory. Afterwards the module will be available in every Powershell instance and also update itself automatically whenever a new release has been published.

Start **Powershell ISE** and copy this script, which downloads the current InstallScript from GitHub, and executes it:
```powershell
# NAVToGit Install Script

$installScript = [Scriptblock]::Create((Invoke-WebRequest -Uri "https://raw.githubusercontent.com/tegosGroup/NAVToGit/master/.install/InstallScript.ps1").Content)
Invoke-Command -ScriptBlock $installScript
```
**Alternatively**, if you do not want to blindly download and execute scripts from the internet, you can copy the complete InstallScript into **Powershell ISE**:
```powershell
# NAVToGit Install Script  

Write-Host("$(Get-Date  -Format "HH:mm:ss") | Starting NAVToGit Module installation") -ForegroundColor White
$approval = Read-Host ("$(Get-Date  -Format "HH:mm:ss") | Do you want to continue? [y/n]")
if ($approval -ne "y") {
	Write-Host("$(Get-Date  -Format "HH:mm:ss") | Cancelled NAVToGit module installation") -ForegroundColor Red
	break
}  

try {
	$obj = Invoke-WebRequest -Uri "https://api.github.com/repos/tegosGroup/NAVToGit/releases/latest" -ErrorAction SilentlyContinue | ConvertFrom-Json -ErrorAction SilentlyContinue
}
catch {
	Write-Host("$(Get-Date  -Format "HH:mm:ss") | No connection to Github.") -ForegroundColor Red
	break
}

$temp = Join-Path -Path $env:TEMP -ChildPath "NavToGitUpdate"
$downloadFile = Join-Path -Path $temp -ChildPath "update.zip"  

Remove-Item -Path $temp -Recurse -Force -ErrorAction SilentlyContinue > $null
New-Item -path $temp -ItemType Directory > $null  
Write-Host("$(Get-Date  -Format "HH:mm:ss") | Downloading latest release...") -ForegroundColor Cyan
Invoke-WebRequest -Uri $obj.zipball_url -OutFile $downloadFile  

Write-Host("$(Get-Date  -Format "HH:mm:ss") | Extracting download zip") -ForegroundColor White
Expand-Archive -Path $downloadFile -DestinationPath $temp -Force  

$userPath = "$([System.Environment]::GetFolderPath([System.Environment+SpecialFolder]::MyDocuments))\WindowsPowerShell\Modules\NAVToGit"

if (-not (Test-Path -Path $userPath)) {
	Write-Host("$(Get-Date  -Format "HH:mm:ss") | Creating directory C:$userPath") -ForegroundColor Cyan
	New-Item -Path $userPath -ItemType Directory > $null
} 

Write-Host("$(Get-Date  -Format "HH:mm:ss") | Moving new files") -ForegroundColor Cyan
Robocopy (Get-ChildItem  $temp)[0].FullName $userPath /mov /mir /xd .git > $null  

Write-Host("$(Get-Date  -Format "HH:mm:ss") | Deleting temp folder $temp") -ForegroundColor White
Remove-Item -Path $temp -Recurse -Force  

Write-Host("$(Get-Date  -Format "HH:mm:ss") | Creating Desktop Shortcut for GUI") -ForegroundColor White
$WshShell = New-Object -comObject WScript.Shell
$Shortcut = $WshShell.CreateShortcut("$([System.Environment]::GetFolderPath([System.Environment+SpecialFolder]::Desktop))\Show-NAVToGitGui.lnk")
$Shortcut.TargetPath = "$env:WINDIR\system32\WindowsPowerShell\v1.0\powershell.exe"
$Shortcut.Arguments = "-command Show-NAVToGitGui"
$Shortcut.Save()  

Write-Host("$(Get-Date  -Format "HH:mm:ss") | NAVToGit Module has been installed.") -ForegroundColor Green
```
### Step 2 - Creating your first configuration
Setup your first config with the GUI. These settings will configure the NAV Database <-> Git source connection.

You can either use the created **Desktop shortcut** *or* start an instance of **Powershell** and enter the following command:
```powershell
Show-NavToGitGui
```

![image](https://user-images.githubusercontent.com/58514804/74413498-cf892800-4e3f-11ea-8af9-dade45505e2d.png)
At first start this configuration window will be empty and ask you to enter your first configuration. Please fill out all fields, you can find further description for  each field below.

Config Parameter |  Description
------------ | -------------
NAV Version / RTC Path  | All NAV versions installed on the computer are displayed and can be selected. In addition, the corresponding path to the finsql.exe of the version is shown in the brackets behind.
SQL Server Name | Specifies the used SQL Server, e.g. HOSTNAME\SERVERNAME.
Database Name | The name of the NAV database.
Tempfolder | For both import and export, a temporary folder is required in which the objects are saved for comparasion with the specified git directory and deleted afterwards. Here you can choose where the folder will be created at runtime. By default it is in the %temp% folder.
Git Path | Here you can specify the folder of the desired git directory in which the objects are located.
Authentication | The choice is between Windows or UserPassword authentication.
Enable Third Party Fob Export | **Default:** false <br/> With this checkbox checked, you say that you want to export and import the areas of the ThirdPartyAreas.json. When exporting, the corresponding areas are exported as Fob and saved in an explicit Fob folder. On import, the ranges are imported as fob. 
Compile Objects |  **Default:** false <br/> By checking this Box the imported objects will be compiled if possible.

### Step 3 - Importing objects into your local database
To start working with the given objects you have retrieved from your projects Git repository you first need to **import** all objects from Git into your local database. This will update all objects in your database to the Git version. After importing the objects in your local database and your Git repository will be the same.

You can now start your developing process inside C/Side just as you normally would.

### Step 4 - Exporting objects back to the Git repository
After developing the next step is to export all changed objects back to the Git repository. You can do this by **exporting** all objects from your local database to the Git repository. This step will again synchronize database and Git, but this time the Git objects will be updated to your local database objects versions.

### Congratulations, you have completed your first development with the NAVToGit-Module :)
Please see our [wiki](https://github.com/tegosGroup/NAVToGit/wiki) for further information regarding other commands and features this module supports. If you have any **issues**, found **bugs**, or have ideas for further **improvements** do not hesitate to leave feedback in the [issues](https://github.com/tegosGroup/NAVToGit/issues) section!