All configuration files can be found in `%APPDATA%\NavToGit`. During module import all config files are automatically created.

## config.json
This file is used to store different configurations to run the functions with.

```json
{
    "active":  "Demo",
    "Demo":  {
                 "RTCPath":  "C:\\ProgramData\\NavContainerHelper\\13.6.29777.0-de-Files\\RoleTailoredClient\\Program Files\\Microsoft Dynamics NAV\\130\\RoleTailored Client",
                 "DatabaseName":  "CRONUS",
                 "Tempfolder":  "C:\\temp",
                 "GitPath":  "C:\\git\\Demo",
                 "SQLServerName":  "NavToGitDemo",
                 "Authentication":  "Windows",
                 "EnableThirdPartyFobExport":  false,
                 "CompileObjects":  false
             }
}
```

## gui.config.json
`CompareToolPath` Allows you to choose your own preferred compare tool

`CompareToolParameter` Please set up the parameters with which your compare tool has to be started

```json
{
    "CompareToolPath":  "C:\\Program Files\\KDiff3\\kdiff3.exe",
    "CompareToolParameter":  "%1 %2",
    "DarkMode":  false,
    "MainWindowPosition":  {
                               "x":  -913,
                               "y":  147
                           }
}
```

## ThirdPartyIdAreas.json
All ID areas defined will not be exported as txt to the git folder. If you enable `EnableThirdPartyFobExport`, one fob / ThirdParty will be created during export. It is possible to store one ThirdPartyIdAreas.json for one Repo by creating this file in the repository. If this file is not given in repo, the central file from %appdata% will be used.

```json
{
    "Third Party 01": {
        "from": 50000,
        "to": 51000
    },
    "Third Party 02": [
        {
            "from": 52000,
            "to": 53000
        },
        {
            "from": 53500,
            "to": 54000
        },
        {
            "from": 60000,
            "to": 61000
        }
    ]
}
```