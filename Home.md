Morten Nielsen edited this page on Jun 5, 2017 · 9 revisions
Welcome to the openzwave-dotnet-uwp wiki!

For more full examples, check out the sample apps.

Compiling from scratch? See Compiling-OpenZWave

[Getting Started](#)Getting Started
***
[Getting Started](Getting Started)
The API reference can be found here: (https://openzwave.github.io/openzwave-dotnet-uwp/doc/)

Installing
Package can be referenced via NuGet:

PM> Install-Package OpenZWave -Pre
Note that .NET applications must be set to compile for x86 and not AnyCPU or x64 (this does not apply to UWP apps which also supports x64 and ARM).

Deploying configuration files
If using NuGet, ignore this.

It's important that you deploy all the XML configuration files from \open-zwave\config**. into the /config/ folder of your app. The sample apps uses a DeployConfigFiles.targets file to do this (via msbuild) by including this in your project:
