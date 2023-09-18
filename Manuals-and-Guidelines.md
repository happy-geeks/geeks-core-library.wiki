# Configuring a server to run an GCL website
At the moment, we run our websites on Windows servers with IIS. These instructions are for doing the same. We will probably add more instructions for other systems (Linux, Docker) in the future.

## Windows
First you need to install the .NET 7 hosting bundle, you can download if from [the .NET website](https://dotnet.microsoft.com/en-us/download/dotnet/7.0). Pick the download `ASP.NET Core Runtime 7.x`:

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/13225534-b63b-424f-a25d-1f9fc14df429)

Then you need to create the website and application pool in IIS. 
For the application pool you should change some settings; Set .NET version to No Managed Code, Start Mode to AlwaysRunning and Idle Time-out to 0. The first option is needed for .NET Core to work, the other options are to make sure the application pool is always running, so that the first user on the site also had good performance.

![image](https://github.com/happy-geeks/geeks-core-library/assets/35449373/baa72b3a-199a-4370-b804-a4700c593541)

