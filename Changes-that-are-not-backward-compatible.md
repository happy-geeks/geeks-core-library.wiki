This page is for showing an overview of all changes per version that are not backward compatible, so that you know what you need to change if you want to update the GCL to a newer version.

# 5.3.2506.1 (June 3, 2025)
* Removed the legacy `WriteToTrace` function from the `CmsComponent` class. If you have a GCL module that uses this class, you should replace all `WriteToTrace` calls with calls to functions from `ILogger`.

# 5.2.2503.3 (Match 11, 2025)
* Some time ago, we added functionality to secure/protect files in our database, via the column `protected`. If this column is set to `1`, then that particular file can only be loaded via (temporary) encrypted IDs, to prevent them from being publicly accessible. However, we almost never used this functionality and it was disabled by default. Since this version, we enable this security by default for all files, except images, videos and HTML files. In Wiser we added a new manual migration that you should execute when you are ready to enable this protection for all previously existing files. In most cases this can be executed safely, except when your website offers files for download, other than images or videos. In that case you will have to set `protected` back to `0` for those files, so make sure you do your research _before_ you run this migration in Wiser. You can run this migration via the admin module of Wiser, via the new `Migrations` tab.

# 5.2.2503.1 (March 5, 2025)
* There were still some issues that projects who don't need a HTML to PDF converter, would get errors about missing `EvoPdf.Chromium` packages. To fix this, we removed all Evo PDF code entirely from the base GCL library and created [a new library that contains the Evo PDF implementation](https://github.com/happy-geeks/geeks-core-library-evopdf). Projects only need to load this new library if they need Evo PDF, otherwise can skip that and not get errors about missing Evo PDF dependencies anymore.

# 5.1.2502.1 (February 19, 2025)
* Evo PDF is no longer included in the NuGet package of the GCL. This is because Evo PDF has separate packages for Linux and Windows. The GCL is always built on Linux, which meant that we always only included the Linux version of Evo PDF. That caused issues for projects that run on Windows. This changes fixes that by moving the responsibility of loading the correct version to the projects that use the GCL. If your project does not need functionality for converting HTML to PDF, then you don't have to change anything. If it does, then you have to add a reference to `EvoPdf.Chromium.Windows` and/or `EvoPdf.Chromium.Linux` to your project. More information can be found [on the Wiki](https://github.com/happy-geeks/geeks-core-library/wiki/Converting-HTML-to-PDF).

# 5.0.2501.2 (January 17, 2025)
* Moved cache directories to outside the `wwwroot`. This is needed because .NET 9 is stricter with loading static files. The cached html files that the GCL generates often have too long paths, which causes issues now. .NET 7 was more lenient with that. But it didn't make much sense that we had the cache files there anyway; The `wwwroot` is publicly accessible, but cache files shouldn't be.

# 5.0.2501.1 (January 17, 2025)
* Upgrade to .NET 9.

# 4.2.10 (May 28, 2024)
* Not long ago, functionality was added for webshops that made it possible to setup payments without using the OrderProcess component. After some discussion we decided that we don't want this, because it makes the GCL harder to maintain and it has some security risks. Therefor we decided to remove that functionality again. It's now only possible to setup a checkout with payments via the OrderProcess component, like it was in the past.

# v4.2.5 (April 26, 2024)
* Made the function `GetInvoiceNumberFromRequest` from `IPaymentServiceProviderService.cs` async.
* Upgraded EVO PDF to version 10. This requires a new license for Evo PDF, if you use it.

# v4.2.0 (March 21, 2024)
* We added the column `parent_item_id` to the automatic aggregation tables. This column only gets added for new tables, not existing ones. So if you already this an aggregation table for wiser_item, then you need to add this column manually. See this PR: https://github.com/happy-geeks/geeks-core-library/pull/533

# v4.0.0 (September 5, 2023)
* We split the GCL into multiple smaller packages. The things that have been split off from the base GCL are:
  * The configurator component. This has become a private repository for Happy Horizon and is no longer publicly available.
  * All payment service providers have been moved to separate projects and NuGet packages, so that we don't need to load all providers when most websites only need 1 or 2.

# v3.0.0 (March 3, 2023)
* Upgraded from .NET 6 to .NET 7. To use this new version, you need to do a few things in your project:
    1. Download the .NET 7 hosting bundle and the SDK from [here](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) and install them on the webserver(s) where you run your project. Also install the SDK on your development computer.
    1. Right click your project in Visual Studio or Rider and open the options. Then change the target Framework to .NET 7 and the language version to "C# latest minor (default)". In Visual Studio you might not have the option to change the language version, then you can do it by editing the csproj file manually and adding the following line to the first PropertyGroup element: `<LangVersion>default</LangVersion>`
    1. Update all NuGet packages to the latest versions, including GeeksCoreLibrary.
    1. Check the workflow files in GitHub, if they contain a specific .NET version, you'll have to update them to use .NET 7.0.
    1. The first time deploying the website after upgrading to .NET 7, you need to delete all files from the website folder, otherwise there is a big chance that the website will not start. This is caused by some .NET 6 dll files that might be leftover because the GitHub automatic deploy does not delete missing files, it only overwrites existing files.

# v2.2.8 (December 9, 2022)
* Loading images with an ordering number, no longer orders by `id`. Instead, it orders by the `ordering` column of `wiser_itemfile`. This means that it's possible that some websites suddenly show different images by default. However, this functionality is not used very often, so it shouldn't happen often. This can easily be fixed by changing the order number you're loading, or by changing the ordering in the database.

# v2.0.0 (May 27, 2022)
* Upgraded from .NET 5 to .NET 6. To use this new version, you need to do a few things in your project:
    1. Download the .NET 6 hosting bundle from [here](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-6.0.5-windows-hosting-bundle-installer) and install it on the webserver(s) where you run your project.
    1. Right click your project in Visual Studio or Rider and open the options. Then change the target Framework to .NET 6 and the language version to "C# latest minor (default)". In Visual Studio you might not have the option to change the language version, then you can do it by editing the csproj file manually and adding the following line to the first PropertyGroup element: `<LangVersion>default</LangVersion>`
    1. Open the file `Startup.cs` in your project en check if it has a line that says `services.AddSession`. If that is the case, remove that line (the GCL does this now, so we don't have to add that line in every project anymore).
If you don't remove this line, you will get the following exception: `Unable to resolve service for type 'Microsoft.Extensions.Caching.Distributed.IDistributedCache'`
    1. Update all NuGet packages to the latest versions, including GeeksCoreLibrary.

# v1.4.24 (May 05, 2022)
* Changed `WiserItemsService.UpdateAsync` to now longer allow anyone to change the entity type of an item. It's really weird to change the entity type of an item in most cases, that should almost never happen. If you do really need to change the entity type, use the function `ChangeEntityTypeAsync` instead of `UpdateAsync`.

# v1.2.6 (Mar 03, 2022)
* Made improvements to make the GCL more secure:
    * Changed the method `StringExtensions.ToMySqlSafeValue`, it no longer has a default value for the parameter `enclodeInQuotes` to force developers to think of how to use it. This method is only safe to use if there are quotes around the value, so you should only set the parameter `enclodeInQuotes` to `false` if you manually add quotes around the value in your query. But if possible you should always use database parameters instead of directly adding a dynamic value to a query.
    * When doing string replacements for a query, they will now always create database parameters instead of placing the value directly in the query. This could break some queries where quotes are added around the replacement variable, such as `WHERE x = 'foo_{bar}'`, this would then be replaced by `WHERE x = 'foo_?sql_bar'` and because there are quotes around it, SQL will take that as a literal string instead of a parameter and therefor this query will no longer return the expected results. To fix this, you should change this query to `WHERE x = CONCAT('foo_', '{bar}')`, which will be replaced by `WHERE x = CONCAT('foo_', ?bar)`, which will return the expected results.
    * All replacements for strings that are not queries, will now be HTMLEncoded by default to prevent javascript injections on the site. This will break some pages/sites that get HTML from the database and want to replace that in a template. To fix this, you can use the `Raw` replacement extension. So for example, if you had a template like this: `<div>{html}</div>` you would need to change that to this: `<div>{html:Raw}</div>`. Be careful when using this, because this will make it possible to inject javascript on the page. You should only do this for values that website users have no influence on.
