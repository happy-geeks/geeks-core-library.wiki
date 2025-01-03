# Introduction
The GCL supports [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) for storing secrets. This has been added as an alternative to the `appsettings-secrets.json` that we used in the past. This is available in versions 4.4.0 and later. With the AWS secrets manager we can safely store all our secrets without needing to store them in a plain text JSON file.

We use the [AWS SDK](https://www.nuget.org/packages/AWSSDK.SecretsManager) for this functionality. If the application is hosted on AWS ECR services, then this SDK can directly communicate with the AWS Secrets Manager, without us needing to supply any credentials at all. If the application is hosted/ran somewhere else (for example locally on a developer PC), then you do need to supply credentials for the Secrets Manager API. More information about that further in this document.

# Using the AWS Secrets Manager in your GCL project
## Adding the secrets to AWS Secrets Manager
Each project should have their own account in AWS. That account then needs to have permissions to the Secrets Manager and ECR. To add the secrets to AWS, you need to login via their [cloud console](https://eu-north-1.signin.aws.amazon.com/) with the credentials that you have been given. Next, go to [the list of secrets](https://eu-central-1.console.aws.amazon.com/secretsmanager/listsecrets?region=eu-central-1), this is where you add all your secrets. Generally we add one secret per environment. They should be named like this:
* `Development/appsettings-secrets`
* `Test/appsettings-secrets`
* `Acceptance/appsettings-secrets`
* `Live/appsettings-secrets`

To add a new secret, follow these steps:
1. Use the `Store a new secret` button on the top right of the page. You will probably see several error messages here, when you have an account that has limited permissions. This is okay, you should still be able to add the secrets.
1. Select `Other type of secret` at the first option.
1. At the next section (`Key/value pairs`), select the tab `Plaintext`.
1. Paste the contents that you'd normally save in the `appsettings-secrets.json` file in the box that appears here.
1. Leave the encryption key on it's default value and click the `Next` button.
1. In the `Secret name` enter one of the values from the list above.
1. The rest of the fields are optional. You can enter a description and tags if you want, but it's not required.
1. Then click `Next` again. On this page you can leave everything on it's default value. You might see an error here, this error can be ignored: ![image](https://github.com/user-attachments/assets/8ac3ecae-4141-4614-acdc-3e80f17c0850)
1. Then click `Next` two more times and the secret will be saved. The secret might not show up right away, but after refreshing the list it should be visible.

## Setting up your application
At the time of writing, the `appsettings-secrets.json` is still the default way of storing secrets. To change this, you have to first adjust the `Program.cs` file of your application. 

For .NET 7 projects the `Program.cs` should look like this:
```C#
using System;
using System.Threading.Tasks;
using GeeksCoreLibrary.Core.Extensions;
using GeeksCoreLibrary.Modules.Amazon.Models;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;

namespace MyApplication;

public class Program
{
    public static async Task Main(string[] args)
    {
        var builder = new ConfigurationBuilder()
            .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
            .AddJsonFile($"appsettings.{Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT")}.json", optional: true);

        var configuration = builder.Build();

        var awsSecretsManagerConfiguration = configuration.GetSection("GCL").GetSection("AwsSecretsManagerSettings").Get<AwsSecretsManagerSettings>();
        if (!String.IsNullOrWhiteSpace(awsSecretsManagerConfiguration?.BaseDirectory))
        {
            await builder.GetAppSecretsFromAwsAsync(awsSecretsManagerConfiguration);
            configuration = builder.Build();
        }

        await CreateHostBuilder(args, configuration).Build().RunAsync();
    }

    private static IHostBuilder CreateHostBuilder(string[] args, IConfiguration configuration) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureWebHostDefaults(webBuilder =>
            {
                webBuilder.UseStartup<Startup>();
            })
            .ConfigureAppConfiguration((_, configurationBuilder) =>
            {
                configurationBuilder.AddConfiguration(configuration);
            });
}
```

This then also requires some changes in the `Startup.cs` file. In the constructor, you probably still have this code:
```C#
// First set the base settings for the application.
var builder = new ConfigurationBuilder()
	.AddJsonFile("appsettings.json", false, true)
	.AddJsonFile($"appsettings.{webHostEnvironment.EnvironmentName}.json", true, true);

// We need to build here already, so that we can read the base directory for secrets.
Configuration = builder.Build();

// Get the base directory for secrets and then load the secrets file from that directory.
var secretsBasePath = Configuration.GetSection("GCL").GetValue<string>("SecretsBaseDirectory");
if (!String.IsNullOrEmpty(secretsBasePath))
{
	builder
		.AddJsonFile($"{secretsBasePath}appsettings-secrets.json", false, false)
		.AddJsonFile($"appsettings.{webHostEnvironment.EnvironmentName}.json", true, true);

	// Build the final configuration with all combined settings.
	Configuration = builder.Build();
}

// Configure Serilog.
Log.Logger = new LoggerConfiguration()
	.ReadFrom.Configuration(configuration)
	.CreateLogger();
```

This needs to be changed to the following:
```C#
// Replace the place holder with the project name.
var logFileSection = Configuration.GetSection("Serilog:WriteTo");
var projectName = Assembly.GetEntryAssembly()?.GetName().Name ?? "Unknown";
var sections = logFileSection.GetChildren().Where(section => (section["Args:path"] ?? "").Contains("{fileName}")).ToList();
sections.ForEach(section => section["args:path"] = section["args:path"]!.Replace("{fileName}", $"{projectName}-{configuration["ASPNETCORE_ENVIRONMENT"]}-"));

// Configure Serilog
Log.Logger = new LoggerConfiguration()
	.ReadFrom.Configuration(Configuration)
	.CreateLogger();
```

Examples for later .NET versions (versions that don't require a `Startup.cs` anymore) will be added later.

Next, you should update all `appsettings.[Environment].json` files. If they still contain the property `SecretsBaseDirectory`, then that should be removed. Then add the following to all the appsettings:
```json
"AwsSecretsManagerSettings": {
    "BaseDirectory": "[Environment]"
}
```
Change `[Environment]` to the first part of the name of the secret that was added in AWS. If you followed this document, it should be either `Development`, `Test`, `Application` or `Live`, depending on the appsettings file. The part `/appsettings-secrets` will be automatically appended by the GCL.

In the `appsettings.Development.json` file, we'll need an extra property, like this:
```json
"AwsSecretsManagerSettings": {
    "BaseDirectory": "[Environment]",
    "ProfileName": "[MyApplication]"
}
```
Replace `[MyApplication]` with the name of the application.

Now your project is ready to use the AWS Secrets Manager when hosting it in AWS and when running/debugging locally. But to be able to run the project locally, follow the instructions in the next section.

## Running and debugging a project locally with AWS Secrets Manager
To be able to use AWS Secret Manager locally, you need to install the AWS CLI. To do this, follow the instructions of [this page](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

After installing the CLI, open a terminal on your computer and run the following command:
```
aws configure --profile [MyApplication]
```
Replace `[MyApplication]` with the name of your application. This has to be the same name as you used in the `AwsSecretsManagerSettings.ProfileName` property in the appsettings of your project. (NOTE: This name is case sensitive, so make sure you use the exact same name.) Then you will be asked to enter some values:
* `AWS Access Key ID`: You should have gotten this value from your IT department or whoever manages your AWS account.
* `AWS Secret Access Key`: You should have gotten this value from your IT department or whoever manages your AWS account.
* `Default region name`: The region that your application runs in on AWS. For Happy Horizon this is `eu-central-1` by default.
* `Default output format`: This is the format that results of CLI commands will be shown in. We usually use `JSON` here, but can be whatever you want. See the AWS documentation for more information on this.

Now the AWS Secret Manager is set up, the AWS SDK will use the credentials that you just set up with the CLI automatically, as long as you used the same profile name in the application as in the CLI.

If you want to see the list of your AWS profiles on your computer, you can use the following command:
```
aws configure list-profiles
```

If you want to see the details of a profile on your computer, you can use the following command (replace `ExampleProject` with the name of the profile):
```
aws configure list --profile ExampleProject
```

## Adding a private key to AWS Secrets Manager
If you want to use a private key (file), this can also be done using AWS Secrets Manager.

### Steps to add the private key
1. Create a new secret in AWS Secrets Manager with a name like `[environment]/rds-proxy-private-key`.
1. Paste the contents of the private key into the secret as plaintext.
1. The secret will look like this:
```yaml
-----BEGIN RSA PRIVATE KEY----- 
(key contents) thaaaaaat willllll haaa
aaave multipleeeeeee lineeeeeeeeeeeess
-----END RSA PRIVATE KEY-----
```

### Configuring the application
Within the `appsettings-secrets.json` file for the environment you want to use it in, add the following configuration under `GCL:DatabaseSshSettings`:
```json
"RetrievePrivateKeyFromAwsSecretsManager": true
```

The `DatabaseSshSettings` settings object will, for example, look like this:
```json
"DatabaseSshSettings": {
    "Host": "12.34.567.89",
    "Port": 22,
    "Username": "xxx",
    "RetrievePrivateKeyFromAwsSecretsManager": true,
    "PrivateKeyPassphrase": "xxx",
    "ExpectedFingerPrint": "xxx"
}
```

### Runtime behavior
When the application runs, the GCL will retrieve the private key secret at runtime from AWS Secrets Manager. The retrieved private key will then be used just as if it were a physical .pem file.

## Using AWS Secrets Manager for projects that are not hosted in AWS
TODO: This has not been tested yet, this will be updated later.
