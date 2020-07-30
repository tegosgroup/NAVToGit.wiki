# How to use the Gui
## Starting the Gui
After importing the module:
`Show-NavToGitGui`
## Structure of the Gui
![image](https://user-images.githubusercontent.com/60692534/88889445-6c018400-d240-11ea-8100-d7040cdc6e75.png)

The structure of the GUI is simple. The upper part is about editing and selecting the desired configuration. In the lower part basic module functions can be started.

Use the first combo box to select a configuration. All previously saved configurations are available there. The currently selected configuration is stored in `config.json` file as active and is used as a base when the functions are executed. 

### New Button
Creates a new configuration. By creating the configuration with this Gui, it is automatically saved to the `config.json` file and can be used immediately after pressing Save.

### Edit Button
Activates editing mode for the currently active configuration. 

### Delete Button
Deletes the selected, active configuration.

### Import, Selective Import, Export, Selective Export, Get Fobs For Delivery
Starts the corresponding functions. Please see [Basic Functions](https://github.com/tegosGroup/NAVToGit/wiki/Basic-Functions) for further details.
#### Selective Import
![selectiveimport](https://user-images.githubusercontent.com/60692534/88895693-24cbc100-d249-11ea-9267-44d1acd5ebfb.png)

Only the objects within the given filters will be imported to the NAV database. You can only filter by ID, other filters are not supported.

**Attention:** The filters entered will be performed 1:1 by the module. Incorrect use may lead to unsynced NAV - Git databases!
#### Selective Export
![selectiveexport](https://user-images.githubusercontent.com/60692534/73855463-677d8500-4834-11ea-9a99-0615747db52f.png)

Only the objects within the given filters will be exported and copied to the Git-folder. You can filter on all fields with which you can filter in the finsql, for example ID, Date, Modified.

**Attention:** The filters entered will be performed 1:1 by the module. ThirdPartyIDAreas will not be skipped and, if you did not specify otherwise in your given filter, ID areas greater than 2.000.000 will also not be skipped automatically!

## Configuration Parameters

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