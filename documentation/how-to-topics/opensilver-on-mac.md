# How to Run an OpenSilver App on Mac

This guide will help you run an OpenSilver application on a Mac using the `dotnet` CLI or an IDE like Visual Studio Code.
## Prerequisites

To run an OpenSilver application on Mac, you need to have the latest .NET SDK installed. At the time of writing this guide, the latest version is .NET 7, which has been tested and works well with OpenSilver. You can download the .NET SDK [here](https://dotnet.microsoft.com/en-us/download) and follow the installation instructions provided on the website.

Use an existing OpenSilver application for this guide. We will use an example located [here](https://github.com/OpenSilver/OpenSilver.Documentation/tree/master/examples/OpenSilverForMac).

## Running the App with dotnet CLI

Follow these steps to run the OpenSilver application using the `dotnet` CLI:

1. Open Terminal and navigate to the Browser folder:
```
cd /Users/user/Downloads/OpenSilverForMac/OpenSilver.Samples.Showcase.Browser/OpenSilverForMac.Browser
```

2. Restore all dependencies:
```
dotnet restore
```

3. Build the project:
```
dotnet build
```

4. Run the project:
```
dotnet run
```

5. Open your favorite browser and navigate to http://localhost:55592 (or use the URL from the output of the previous command).

## Running the App with Visual Studio Code

You can also run the OpenSilver application using Visual Studio Code. Follow these steps:

1. Download and install Visual Studio Code from [here](https://code.visualstudio.com/download).

2. Install the [OpenSilver extension](https://marketplace.visualstudio.com/items?itemName=userware.vscode-opensilver) (version 3.4.2 or later). We also recommend the [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) for C# IntelliSense.

3. Install Google Chrome or Microsoft Edge: debugging requires a Chromium-based browser.

4. Open the solution folder in Visual Studio Code.

5. Press **F5** and select **OpenSilver** when VS Code asks you to choose a debugger. The extension starts the development server and opens the application in the browser with the C# debugger attached.

For more details, see [Visual Studio Code support](/documentation/how-to-topics/visual-studio-code-support.html#running-and-debugging-the-project).
