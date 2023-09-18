# Developing / contributing to the GCL
This documentation will explain some things that you should know when developing/contributing to the GCL.

## File/directory structure
The directory structure of the GCL is made so that each thing has it's own directory. All code related to that thing will be contained in that directory. It will then contain sub directories for each type of code, such as controllers, services, middlewares etc.

The GCL has 4 main directories, these will probably never change anymore:
* **Components**: This directory contains all web components that are included in the GCL, such as a repeater component and an account component. These are `ViewComponents` that only work on websites, not other types of projects.
* **Core**: This contains all generic code that doesn't fit anywhere else and that might be accessed by anything else.
* **Modules**: Modules is what we call specific functionalities that do a certain thing. For example, we have a language module that does things to allow you to build a multi-language application.
* **Views**: This directory is meant for generic views (cshtml files) that are used for certain components or modules.

Each component and module then has one directory in the corresponding main directory. A component or module then contains directories to divide the code by type. We create a new directory when needed, don't add empty directories. So if a component has no controllers, for example, then don't add a directory for controllers. We create directories for everything, so not only the standaard `Controllers`, `Services` and `Models` directories, but also directories like `Enums`, `Helpers`, `Interfaces`, `Exceptions` etc.

Components also have one main class in their root directory. For example, the `Account` component is located in the directory `/Components/Account` and contains the file `Account.cs`, next to the directories `Interfaces`, `Models` and `Services`. This main class is the actual component, this should always be dirrived from `CmsComponent` (which, in turn, is dirrived from `ViewComponent`). But more about this in a next chapter.

## Code conventions
We use the default [C# code conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) from Microsoft, with some additions/changes.
TODO: List our code conventions here.

### Caching
Most things that gets data from the database should get cached whenever possible. The GCL uses dependency injection for most things, for caching we use [the decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern). For this, we use [Scrutor](https://github.com/khellang/Scrutor). This means that you should not write any code for caching in your normal services. Instead, you should create a new service that implements the same interface as the original service. This new service should then only contain code for caching and nothing else. The naming convention for these services are `Cached[OriginalServiceName]` (for example: `CachedAccountsService`). This cache service should then inject it's original interface again (which will be the original service, thanks to the decorator pattern), `IAppCache` and `ICacheService`. We then usually use the `GetOrAddAsync` function of `IAppCache` to handle the caching. Inside that, we call the corresponding function of the original service.

## Creating a new component
First of all, you should think about whether the component you want to make is useful/generic enough to have in the main GCL project. If the component is meant for a specific project and you don't think it's very useful for other projects, then you should create the component in a separate project that implements the GCL via NuGet. Otherwise you can add it to the main GCL project in the directory `Components`. Then we add a policy to that cache with `ICacheService.CreateMemoryCacheEntryOptions`, the first and only parameter is a value of the enum `CacheAreas`, pick a value that suits your service the best or add a new one if none fit.

### Main class
The main class of your component should have the name of your component, without any suffix or prefix, such as `Repeater`. The file should be in the root of your component directory, such as `/Components/Repeater/Repeater.cs`. You should then derive this class from the `CmsComponent<T, T2>` class. As you can see, this needs 2 more classes. `T` should be a model that contains all base settings for your component. These are settings that can be changed when someone sets up this component in Wiser. This model should be derived of `CmsSettings` and should be placed in `Models` directory if your component (for example, `/Components/Repeater/Models/RepeaterSettingsModel.cs`). `T2` needs to be an enumeration that contains all the modes that your component can have. Some components can have different modes (for example the `Account` component, it has modes for logging in, creating accounts, logging out etc), but even if your component only needs 1 mode, you need to create an enum for that. The main class of your component should also have the attribute `CmsObject`, which has the properties `PrettyName`, `Description` and `DeveloperRemarks`. These properties will be shown in Wiser, so developers can easily identity each component in Wiser.

The `CmsComponent` class has some abstract functions that you will have to override in your component. These functions will be called by the GCL once your components needs to be rendered on a web page. The main function for this is `InvokeAsync`, that is what the GCL will call. This function should always look like this:
```C#
/// <inheritdoc />
public override async Task<HtmlString> InvokeAsync(DynamicContent dynamicContent, string callMethod, int? forcedComponentMode, Dictionary<string, string> extraData)
{
    ComponentId = dynamicContent.Id;
    ExtraDataForReplacements = extraData;
    ParseSettingsJson(dynamicContent.SettingsJson, forcedComponentMode);
    if (forcedComponentMode.HasValue)
    {
        Settings.ComponentMode = (ComponentModes)forcedComponentMode.Value;
    }
    else if (!String.IsNullOrWhiteSpace(dynamicContent.ComponentMode))
    {
        Settings.ComponentMode = Enum.Parse<ComponentModes>(dynamicContent.ComponentMode);
    }

    HandleDefaultSettingsFromComponentMode();

    // Check if we should actually render this component for the current user.
    var (renderHtml, debugInformation) = await ShouldRenderHtmlAsync();
    if (!renderHtml)
    {
        ViewBag.Html = debugInformation;
        return new HtmlString(debugInformation);
    }

    // Check if we need to call a specific method and then do so. Skip everything else, because we don't want to render the entire component then.
    if (!String.IsNullOrWhiteSpace(callMethod))
    {
        TempData["InvokeMethodResult"] = await InvokeMethodAsync(callMethod);
        return new HtmlString("");
    }

    var resultHtml = new StringBuilder();

    switch (Settings.ComponentMode)
    {
        case ComponentModes.Login:
            resultHtml.Append(await HandleLoginModeAsync());
            break;
        case ComponentModes.ResetPassword:
            resultHtml.Append(await HandleResetPasswordMode());
            break;
        case ComponentModes.CreateOrUpdateAccount:
            resultHtml.Append(await HandleCreateOrUpdateUserModeAsync());
            break;
        default:
            throw new ArgumentOutOfRangeException(nameof(Settings.ComponentMode), Settings.ComponentMode.ToString("G"), $"Unknown or unsupported component mode '{Settings.ComponentMode}' in 'GenerateHtmlAsync'.");
    }

    return new HtmlString(resultHtml.ToString());
}
```
You can copy/paste this code to your component. The `switch` statement of course depends on which component modes you have in your component. You should create a (preferably private) function called `Handle[NameOfComponentMode]Mode` which should do everything to render your component in that mode and then return the fully rendered HTML. Even if you only have one component mode, this is the recommended way, to keep the code consistent.

You will also have to override the functions `ParseSettingsJson` and `GetSettingsJson`, these functions are meant to deserialize and serialize the settings of your component to and from JSON. These settings will be saved as JSON in the database, but need to be deserialized to your SettingsModel to access them in code. These functions normally look like this:
```C#
/// <inheritdoc />
public override void ParseSettingsJson(string settingsJson, int? forcedComponentMode = null)
{
    Settings = JsonConvert.DeserializeObject<AccountCmsSettingsModel>(settingsJson) ?? new AccountCmsSettingsModel();
    if (forcedComponentMode.HasValue)
    {
        Settings.ComponentMode = (ComponentModes)forcedComponentMode.Value;
    }
}

/// <inheritdoc />
public override string GetSettingsJson()
{
    return JsonConvert.SerializeObject(Settings);
}
```

### Dividing code
Besides the main class we just described, you'll probably also need at least one service and possibly a controller. In general we use services in components for any code that needs to access a database, file system or any other external API or system, to keep the code separated. We also use services here for code that needs to be able to be accessed outside of the component (for example, other components/places sometimes need to know if a user is logged in, so we have functions for that in the `AccountsService` class of the `Account` component). 

### Settings
All components have settings that the developer can set up, to decide how the component should behave, what query/queries it should execute, what HTML it should render etc. These settings can then be changed by adding/editing the component in Wiser. Even if your component doesn't need any specific settings, you still need to follow the first steps.

First you will need the settings model that we talked about earlier in this document. This model should have the name `[YourComponentName]CmsSettingsModel` and should be derived of `CmsSettings`. The `CmsSettings` class contains all base settings that every component needs to have. Then you need to add a setting for setting the ComponentMode of your component, this should always have a default value. Example:
```C#
public Account.ComponentModes ComponentMode { get; set; } = Account.ComponentModes.LoginSingleStep;
````
Next, you should add all the settings that you want your component to have. If you don't need any settings, then you're done. These settings should all be public properties with a getter and a setter. Every property needs to have the `CmsProperty` attribute. This attribute is to indicate how and where the setting should be rendered in Wiser, when a developer is using your component. Settings are divided into tabs and groups. When you edit a component in Wiser, you will see those tabs first. Each tab then contains one or more groups of settings. Each setting needs to have a tab and a group, otherwise it won't be visible in Wiser and developers can't edit it. Each setting should also have a PrettyName and a Description, to properly explain what the setting does and how it works.

Once you have all your settings defined in the settings model, you need to think about whether these settings should have default values for different component modes. Our general rule of thumb is that when the developer adds a component to a page, this component should work immediately, without the developer having to change any settings. Developers can then change the layout and/or behavior of your component by changing these settings. This can be accomplished by having default settings. If your component has multiple modes, each mode will most likely need different default settings. (For example, the Account component has modes for logging in and for creating accounts. Both these modes need completely different HTML to work, so we set different HTML in the default settings for each mode.)

To set up these default settings, you need to create a new model for each mode your component has. These models should have the following names: `[YourComponentName][YourComponentMode]SettingsModel` (for example: AccountCreateOrUpdateAccountSettingsModel). The class should be an `internal` class and should contain all the properties of settings with a default value (these properties should also be `internal`). If a setting has no value by default, then you don't need to add it to this model. Each property should then have the `DefaultValue` attribute with the default value for that setting and that component mode. Don't set the default value in the property itself, that won't work.

Here's an example of such a model:
```C#
using System.ComponentModel;

namespace GeeksCoreLibrary.Components.Account.Models;

internal class AccountCreateOrUpdateAccountSettingsModel
{
    [DefaultValue(@"<!-- There must always be a element with ID GclAccountContainer{contentId}, all fields within are sent to the server via ajax, unless you also overwrite the TemplateJavascript. -->
<div id='GclAccountContainer{contentId}'>
    <jform id='GclCreateOrUpdateAccountForm{contentId}' method='POST'>
        <div class='formPanel'>
            <h2>[if({Account_UserId}>0)]Gegevens wijzigen[else]Account maken[endif]</h2>
            {error}
            {repeat:fields}
            <div class='formRow'>
                <label for='{property_name}{contentId}'>{display_name}</label>
                <input type='{inputtype}' name='{property_name}' id='{property_name}{contentId}' value='{value:htmlencode}'>
            </div>
            {/repeat:fields}
            <div class='formRow'>
                <label for='new-password{contentId}'>Nieuw wachtwoord</label>
                <input type='password' name='new-password' id='new-password{contentId}'>
            </div>
            <div class='formRow'>
                <label for='new-password-confirmation{contentId}'>Nieuw wachtwoord herhalen</label>
                <input type='password' name='new-password-confirmation' id='new-password-confirmation{contentId}'>
            </div>
            <div class='formRow'>
                <button type='submit' class='btn btnSend'>Opslaan</button>
            </div>
        </div>
    </jform>
</div>")]
    internal string Template { get; }

    [DefaultValue(@"<!-- There must always be a element with ID GclAccountContainer{contentId}, all fields within are sent to the server via ajax, unless you also overwrite the TemplateJavascript. -->
<div id='GclAccountContainer{contentId}'>
    [if({isLoggedIn}=true)]
    <p>Jouw account is aangemaakt en je ben automatisch ingelogd.</p>
    [else]
    <p>Jouw account is gewijzigd/aangemaakt.</p>
    [endif]
</div>")]
    internal string TemplateSuccess { get; }

    [DefaultValue(@"<div class='error'>
    [if({errorType}=)]
    <p>{error}</p>
    [endif]
    [if({errorType}=PasswordsNotTheSame)]
    <p>Vul a.u.b. 2 keer hetzelfde wachtwoord in.</p>
    [endif]
    [if({errorType}=EmptyPassword)]
    <p>Vul a.u.b. alle velden in.</p>
    [endif]
    [if({errorType}=PasswordNotSecure)]
    <p>Wachtwoorden moeten minimaal 1 kleine letter, 1 hoofdletter en 1 cijfer bevatten en minimaal 8 tekens in totaal bevatten.</p>
    [endif]
    [if({errorType}=UserAlreadyExists)]
    <p>Er bestaat al een gebruiker met deze gebruikersnaam en/of e-mailadres.</p>
    [endif]
    [if({errorType}=Server)]
    <p>Er is een onbekende fout opgetreden. Probeer het a.u.b. nogmaals of neem contact op met ons.</p>
    [endif]
</div>")]
    internal string TemplateError { get; }

    [DefaultValue(@"INSERT INTO wiser_item (entity_type, moduleid, title, added_by) VALUES (?entityType, 600, ?login, 'website');
SELECT LAST_INSERT_ID() AS id;")]
    internal string CreateAccountQuery { get; }

    [DefaultValue("UPDATE wiser_item SET title = ?login, changed_by = 'website' WHERE id = ?userId")]
    internal string UpdateAccountQuery { get; }
}
```

That is how you create a web component in the GCL that can be configured via the Template module of Wiser and rendered by the GCL website. For more information you can look at other components in the GCL or contact us.

## Creating new version / nuget package
TODO