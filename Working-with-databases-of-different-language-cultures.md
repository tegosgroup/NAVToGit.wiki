NAVToGit allows you to synchronize databases between different system cultures. The script automatically converts all database objects into a configured shared database culture which can then be version controlled via git.

Place a `RepoConfig.json` config file inside the root folder of your git database files to define the culture used for object export.
```bash
<gitfolder>
│   .gitignore
│
├───<databasefolder>
│   │   RepoConfig.json
│   ├───codeunit
│   ├───menusuite
│   ├───page
│   ├───query
│   ├───report
│   ├───table
│   └───xmlport
│
```

## RepoConfig.json
This config defines the culture used for the git objects. If the config file does not exist, the system culture will be used as default.
```
{
    "RepoCulture": "de-DE"
}
```