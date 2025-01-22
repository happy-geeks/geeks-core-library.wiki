# Configuring a server to run an GCL website
This documentation is for running an GCL application on a Windows Server with IIS. We also support running the GCL in Docker containers. Documentation and examples for this will be added later.

## Windows
First you need to install the .NET 9 hosting bundle, you can download if from [the .NET website](https://dotnet.microsoft.com/en-us/download/dotnet/9.0). Pick the download `ASP.NET Core Runtime 9.x`:

![image](https://github.com/user-attachments/assets/5ce6a2d2-5fba-4555-adfa-68a4b037ccea)

Then you need to create the website and application pool in IIS. 
For the application pool you should change some settings; Set .NET version to `No Managed Code`, Start Mode to `AlwaysRunning` and Idle Time-out to `0`. The first option is needed for .NET Core to work, the other options are to make sure the application pool is always running, so that the first user on the site also had good performance.

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/baa72b3a-199a-4370-b804-a4700c593541)

### Enabling "Long Paths"
It may be a good idea to enable "Long Paths" on Windows Server machines, as checkout paths during a deploy might become very long, longer than Windows allows by default. This is especially true if your repository name is very long. This instruction by Microsoft can be used to enable the setting: [Maximum Path Length Limitation - Win32 apps](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=registry)

A reboot is not required.

# Using the GCL in other projects
## Creating a new website that uses the GCL
We have created a template project on GitHub that can be used as a base for creating a new GCL website. This will have everything setup and configured to be able to quickly start developing a new website. This template can be [found here](https://github.com/happy-geeks/Gcl-Template). You can create a new project from it, by clicking the green button `Use this template` on the top right.

After you did this and cloned your new project to your computer, you should change the name of the directies and files from `Gcl-Template` to the name of your new project and also open the `Gcl-Template.csproj` and `Gcl-Template.sln` files to change the name there as well.

# Setting up automatic deployment for an GCL project
We recommend the use of GitHub actions to automatically deploy your project during certain conditions. Here are the instructions to set this up the way we recommend. For now, this is only for Windows servers without docker (but that will probably change in the future).

## GitHub action runner
To be able to setup a GitHub action runner, you will need to have admin permissions for your project, otherwise you won't have access to the `Settings` tab of your project on GitHub.

### Installing self hosted action runner
First we need to download and install a self hosted action runner. You can do this by opening your project on GitHub, going to `Settings` --> `Runners` and clicking on `New self-hosted runner`:

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/25af7e15-b9de-4fbc-9a8e-79e4c60de698)

Then select the correct operating system. In our case, this is Windows x64. Below that, you should see instructions with several terminal commands. These commands need to be executed in PowerShell or CMD on the server that will host the project. When executing these commands, you will be asked several questions:
1. `Enter the name of the runner group to add this runner to` --> If you have many projects, you could add runners to groups to keep better track of them. Otherwise you can just press enter here to use the `default` group.
1. `Enter the name of runner` --> Here you should enter a clear and descriptive name for the runner. This name will become visible on GitHub, so make sure you give it a name that is easily identifiable.
1. `This runner will have the following labels: 'self-hosted', 'Windows', 'X64' Enter any additional labels (ex. label-1,label-2)` --> These labels can later be used in the GitHub actions to specify which runner(s) should run your action. If your project runs on multiple servers, it's recommended to give a unique label to each server. It's always possible to change or add these labels later, via the GitHub website.
1. `Enter name of work folder` --> This is not very important, we recommend to just press enter here to use the default `_work` folder.
1. `Would you like to run the runner as service? (Y/N)` --> Enter `Y` here for Yes. We need this to run as a service for automated deployments.
1. `User account to use for the service` --> You can just press enter here to use the default user `NT AUTHORITY\NETWORK SERVICE`.

If you have an older Windows server, you might get the error `Could not create SSL/TLS secure channel" when executing these commands. To fix that error, you can execute this command, which will enable TLS 1.2 on your server:
```PowerShell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

After this is done, open the `Services` list of Windows, find the `GitHub Actions Runner` service and open it's properties. Then go to the tab `Log on` en change this to use `Local System Account` and finally restart the service. If you don't do this, the action runner will not have the correct permissions to do everything.

### Setting up secrets/variables
The workflows we use, need to know the name of the application pools that the project runs in and the locations on the harddisk where the project is located. We add these values as variables, so that we can use the same workflow files for all projects. So you should add variables named `APPLICATION_POOL_TEST`, `APPLICATION_POOL_LIVE` (these should contain the full name of the corresponding application pools), `PUBLISH_LOCATION_TEST` and `PUBLISH_LOCATION_LIVE` (these should contain the absolute path of the root directory of the project, such as `C:\inetpub\wwwroot\mywebsite.com`). If you have more environments, such as an acceptance environment, you can add more variables for those. Or if you have a separate server for each environment and the application pool names and project directories are the same on all servers, then you could only add 1 secret for the application pool and one for the project directory and use that for all deployments.

To add these variables, go to the `Settings` of your project on GitHub, then `Secrets and variables` --> `Actions`, then go to the tab `Variables` and click the button `New repository variable`:

![image](https://github.com/user-attachments/assets/3a27e7c9-a9ff-4c46-bced-9773c98deb76)

If you have any sensitive information, such as API keys or passwords, you should add them to the section secrets instead of variables. But note that these secrets cannot be read anymore after adding (variables can). If you open then later, they will seem to be empty when they're not. This is because they're, well, secrets.

### Setting up the workflows
You should set up one workflow for each environment. We usually have a test or acceptance and a live/production environment, which is 2 workflows. To add a new workflow, you can go to your project on GitHub, then `Actions` --> `New workflow`:

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/2d905342-b762-40a0-be3b-91c4ad416406)

Then click on `set up a workflow yourself`:

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/2535469f-ca1c-4bec-abeb-040265f4f282)

Then you can add your configuration for the workflow, to set up automatic deployment. What we usually do is to set it up so that any push to the `develop` branch will trigger a deployment to the test and/or acceptance environments and any new release will trigger a deployment to the live/production environment.

Here is an example of a yml file to deploy to test:
```yml
name: Publish to test

on:
  push:
    branches:
      - develop

jobs:
  build:

    runs-on: self-hosted

    steps:
    - uses: actions/checkout@v4

    - name: Restore dependencies
      run: dotnet restore
      
    - name: Build
      run: dotnet build --no-restore
      
    - name: Test
      run: dotnet test --no-build --verbosity normal
      
    - name: Stop application pool
      run: Stop-WebAppPool -Name ${{ vars.APPLICATION_POOL_TEST }}

    - name: dotnet publish 
      run: dotnet publish -c Release -o "${{ vars.PUBLISH_LOCATION_TEST }}" --self-contained true  -r win-x64 /p:EnvironmentName=Test
      
    - name: Start application pool
      if: ${{ always() }}
      run: Start-WebAppPool -Name ${{ vars.APPLICATION_POOL_TEST }}
```
This workflow will trigger a deployment on any push to the branch `develop`.

An example for acceptance environment:
```yml
name: Publish to acceptance

on:
  push:
    branches:
      - staging

jobs:
  build:

    runs-on: self-hosted

    steps:
    - uses: actions/checkout@v4

    - name: Restore dependencies
      run: dotnet restore
      
    - name: Build
      run: dotnet build --no-restore
      
    - name: Test
      run: dotnet test --no-build --verbosity normal
      
    - name: Stop application pool
      run: Stop-WebAppPool -Name ${{ vars.APPLICATION_POOL_ACCEPTANCE }}

    - name: dotnet publish 
      run: dotnet publish -c Release -o "${{ vars.PUBLISH_LOCATION_ACCEPTANCE }}" --self-contained true  -r win-x64 /p:EnvironmentName=Acceptance
      
    - name: Start application pool
      if: ${{ always() }}
      run: Start-WebAppPool -Name ${{ vars.APPLICATION_POOL_ACCEPTANCE }}
```
This workflow will trigger a deployment on any push to the branch `staging`.

And here is one for live/production:
```yml
name: Publish to live

on:
  push:
    tags:
    - v*

jobs:
  build:

    runs-on: self-hosted

    steps:
    - uses: actions/checkout@v4
    
    - name: Restore dependencies
      run: dotnet restore
      
    - name: Build
      run: dotnet build --no-restore
      
    - name: Test
      run: dotnet test --no-build --verbosity normal
      
    - name: Stop application pool
      run: Stop-WebAppPool -Name ${{ vars.APPLICATION_POOL_LIVE }}

    - name: dotnet publish 
      run: dotnet publish -c Release -o "${{ vars.PUBLISH_LOCATION_LIVE }}" --self-contained true  -r win-x64 /p:EnvironmentName=Live
      
    - name: Start application pool
      if: ${{ always() }}
      run: Start-WebAppPool -Name ${{ vars.APPLICATION_POOL_LIVE }}
```
This workflow will trigger when a new tag has been created that starts with `v`.

# Creating new live/production releases
This will explain how we, at Happy Horizon, create new releases for our projects. If you're an employee of Happy Horizon you need to follow these guidelines, otherwise it's of course up to you.

First you should edit any `.csproj` file in your project and increase the version number there. Then commit and push this to the `develop` branch. After that, merge everything from `develop` to `main`.

Next, open your project on GitHub and go to `Code` (which is the first and default tab). Make sure the branch `main` is selected (which is should be by default) and then click on `Releases` on the sidebar:

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/e4ed4439-fe71-4f55-8f28-6cc2e33c9be1)

Now click the button `Draft a new release` on the top-right. Then click `Choose a tag` and enter the letter `v`, followed by the new version number (for exampple: `v1.2.3`) and click `+ Create new tag: v1.2.3 on publish`:

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/477ecc30-d9bd-45d3-b09e-9aef2981ace9)

Then you can enter a title and description for the new release. We usually leave the title empty (it will use the tag name as title then) and we auto generate the description via the button `Generate release notes`. After using that button, you should always check if everything is correct and nothing is missing. Once that is done, you can use the `Publish release` button. If you have the workflows set up as described in [Setting up the workflows](#setting-up-the-workflows), this will automatically trigger a deploy to this environment.

# Permissions (caching)
The GCL had the option to cache the output of templates and components to HTML files. The GCL also caches all images that are loaded from the database. To make this work, the IIS application pool needs to have permissions to write files into certain directories. For GCL versions 5.0.2501.1 and later, this is the `App_Data` directory (which should contain the subdirectories `OutputCache` and `FilesCache`), which is located in the root of the website. Older versions of the GCL use the directories `wwwroot/contentcache` and `wwwroot/contentfiles` for that.

You can set this up by doing the following:
1. Right click the directory and choose `Properties`.
1. Go to `Security` and click the `Edit` button: 
![image](https://github.com/user-attachments/assets/d3bf5092-1734-453d-828c-1b0c14421160)
1. Check the a line already exists with `IIS_IUSRS`. If it doesn't, add it by using the `Add` button, then type `IIS_IUSRS` in the text field, click the `Check names` button and click `OK`.
![image](https://github.com/user-attachments/assets/f92e8264-2ec1-4ad7-a40f-dc7f102be545)
1. Select the line with `IIS_IUSRS` and check the checkbox in the `Allow` column at the `Modify` row, then click `OK` twice.
![image](https://github.com/user-attachments/assets/5cbc1ea3-4062-469f-aa6d-723493e37c66)