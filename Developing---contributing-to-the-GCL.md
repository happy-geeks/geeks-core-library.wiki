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

## Creating a new component
First of all, you should think about whether the component you want to make is useful/generic enough to have in the main GCL project. If the component is meant for a specific project and you don't think it's very useful for other projects, then you should create the component in a separate project that implements the GCL via NuGet. Otherwise you can add it to the main GCL project in the directory `Components`.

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
All components have settings that the developer can set up, to decide how the component should behave, what query/queries it should execute, what HTML it should render etc.