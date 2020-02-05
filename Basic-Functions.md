### Import-FromGitToNav *-useConfig <ConfigName> -compile*
Imports selected different objects from git repository to the NAV database.
The parameter `useConfig` specifies the configuration which will be used. With given switch `compile` the imported objects will be compiled, if possible. This switch overrides the current `CompileObjects` setting temporarily.

![import](https://user-images.githubusercontent.com/60692534/73855460-66e4ee80-4834-11ea-833e-def9efd122c7.png)

During import you can choose to import all changed objects, select some of them or cancel the operation. The selection window also allows you to compare changes with the configured compare tool inside `gui.config.json`

![importchanges](https://user-images.githubusercontent.com/60692534/73855462-677d8500-4834-11ea-8625-538b825a3e04.png)

### Export-FromNAVToGit *-customFilter <Filter> -useConfig <ConfigName>*
Without entering any parameter all objects of the active configuration will be exported. 
The parameter `customFilter` hands over the filter of the objects which you want to export. Example: `Export-FromNAVToGit -customFilter “codeunit=ID=2..10;modified=No;table=ID=10..20”`
The parameter `useConfig` specifies the configuration which will be used.

![export](https://user-images.githubusercontent.com/60692534/73855458-66e4ee80-4834-11ea-92a4-5279aa4d4551.png)

### Show-AvailableNAVVersions
All available Nav Versions with path to the related RoleTailoredClient will be shown.

### Set-ActiveNAVToGitConnection *-ConfigToActivate <ConfigName>*
The entered configuration in the parameter `ConfigToActivate` will be stored in the `config.json` as active. 
Starting the command without parameter will show all available configurations and call you to select one.