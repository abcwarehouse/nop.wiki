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

## Upgrading Plugin

1. Copy Plugin from old source.
2. Update runtime in `.csproj`, version in `plugin.json`.
3. Add to solution. (`dotnet sln add`)
4. Run `dotnet restore`
5. Build project, find compilation errors.
6. Fix compilation errors.
7. Build, test functionality.
8. Commit plugin to repo.

## Deploying to Remote Environment

1. Install .NET SDK, Hosting Bundle
2. Turn off Azure Uptime, Close Store
3. Copy current database to new database
4. Turn off App Pool
5. Backup the currently deployed source to C:/NopAbc<version>
6. Clear source, Pull down latest
7. Run /scripts/deploy.ps1
8. Add App Pool to folder permissions (IIS AppPool\NopABC), give full control.
9. Move files from backup to newly deployed source
    * wwwroot/icons/icons_0/favicon.ico
    * wwwroot/images/uploaded/
    * wwwroot/payment-stripe.png
    * wwwroot/Content/
    * wwwroot/ContentAdmin/
    * wwwroot/bundle_images/
    * wwwroot/energy_guides/
    * wwwroot/product_images/
    * wwwroot/product_specs/
    * wwwroot/promo_banners/
    * wwwroot/promotion_forms/
    * wwwroot/rebate_images/
    * wwwroot/sli_art/
    * wwwroot/finance/
    * Misc/
    * Resources/
    * SiteOnTime.xml
    * App_Data/dataSettings.json (change DB if needed)
    * App_Data/appSettings.json
    * App_Data/plugins.json
10. Restart App Pool (May need to copy DLLs from Plugins/bin?)
11. Run CatalogUpdate Process