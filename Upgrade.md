## Starting Upgrade

1. Create a new branch off of `main`
2. Download nop source code, replace all code.
3. Remove unneeded source files.
4. Resolve .gitignore.
5. Remove all unneeded plugins (dotnet sln remove, then delete source folders).
6. Place App_Data files (appsettings.json, dataSettings.json, plugins.json)
7. Run locally (having it convert over current DB), confirm startup and DB migrations.
8. Add SevenSpikes theme, needed plugins, confirm startup and DB migrations.
9. Check into branch.
