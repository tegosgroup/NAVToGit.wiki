### Import-FromGitToNav *-useConfig <ConfigName> -compile*
Imports selected different objects from git repository to the NAV database.
The parameter `useConfig` specifies the configuration which will be used. With given switch `compile` the imported objects will be compiled, if possible.

### Export-FromNAVToGit *-customFilter <Filter> -useConfig <ConfigName>*
Without entering any parameter all objects of the active configuration will be exported. 
The parameter `customFilter` hands over the filter of the objects which you want to export. Example: `Export-FromNAVToGit -customFilter “codeunit=ID=2..10;modified=No;table=ID=10..20”`
The parameter `useConfig` specifies the configuration which will be used.

### Show-AvailableNAVVersions
All available Nav Versions with path to the related RoleTailoredClient will be shown.

### Set-ActiveNAVToGitConnection *-ConfigToActivate <ConfigName>*
The entered configuration in the parameter `ConfigToActivate` will be stored in the json as active. 
Starting the command without parameter will show all available configurations and call you to select one.