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
1. 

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

Examples for later .NET versions (versions that don't require a `Startup.cs` anymore) will be added later.

