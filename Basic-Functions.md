### Import-FromGitToNav *-useConfig <ConfigName> -compile*
Imports selected different objects from git repository to the NAV database.
> **In general it is highly recommended to use the "Standard" function and not use the `customfilter` to make sure, that NAV database and Git database are really in sync and no object has been forgotten.**

You can either specify the imported objects beforehand by using the `customFilter` parameter and enter a filter which specifies the to be imported objects or you can select the to be imported objects after a comparison between NAV Database and Git Objects.
The parameter `useConfig` specifies the configuration which will be used. With given switch `compile` the imported objects will be compiled, if possible. This switch overrides the current `CompileObjects` setting temporarily.

![import](https://user-images.githubusercontent.com/60692534/73855460-66e4ee80-4834-11ea-833e-def9efd122c7.png)

During import you can choose to import all changed objects, select some of them or cancel the operation. The selection window also allows you to compare changes with the configured compare tool inside `gui.config.json`

![importchanges](https://user-images.githubusercontent.com/60692534/73855462-677d8500-4834-11ea-8625-538b825a3e04.png)

### Export-FromNAVToGit *-customFilter <Filter> -useConfig <ConfigName>*
Without entering any parameter all objects of the active configuration will be exported. 
The parameter `customFilter` hands over the filter of the objects which you want to export. Example: `Export-FromNAVToGit -customFilter “codeunit=ID=2..10;modified=No;table=ID=10..20”`
The parameter `useConfig` specifies the configuration which will be used.

![export](https://user-images.githubusercontent.com/60692534/73855458-66e4ee80-4834-11ea-92a4-5279aa4d4551.png)

### Get-FobForDelivery *-useConfig <ConfigName> -OutputPath <path>*
The current database will be compared with the opened git commit. All changes will be exported into fobs  per object-type. The objects you have to delete when you deliver the project will be listed in a txt file. With useConfig you can decide which config to use. By entering OutputPath you can choose the path where the fobs will be exported to directly.
> Due to technical limitations NAVToGit only supports a manual *Get Fobs For Delivery* and *Third Party Fob Export* for NAV6 databases!

### Show-AvailableNAVVersions
All available Nav Versions with path to the related RoleTailoredClient will be shown.

### Set-ActiveNAVToGitConfiguration *-useConfig <ConfigName>*
The entered configuration in the parameter `useConfig` will be stored in the `config.json` as active. 
Starting the command without parameter will show all available configurations and call you to select one.

### Update-NAVToGit
Searches the GitHub repository for new releases and prompts for update if a newer version is found.