# Visual Studio Code support

OpenSilver comes with a Visual Studio Code extension and a dotnet CLI library of templates that provide support for OpenSilver projects.
The OpenSilver extension simplifies working with XAML files within Visual Studio Code, while the OpenSilver Templates NuGet package allows you to create new OpenSilver projects and items from within Visual Studio Code.

## Prerequisites

- The [.NET SDK](https://dotnet.microsoft.com/download).
- A Chromium-based browser (Microsoft Edge, Google Chrome, Chromium or Brave) to run and debug applications.
- We recommend installing the [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) for C# IntelliSense. The [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) is optional: it adds tools such as the Solution Explorer and the Test Explorer, but it is not required to run or debug OpenSilver applications.

## OpenSilver dotnet CLI templates

OpenSilver supports two ways to create a new project starting from a template.
The first is the classic VSIX that installs a few ready-to-use templates in Visual Studio.
The second option is using the cross-platform .NET CLI interface.

### What is the .NET CLI?

The .NET Command-Line Interface (CLI) is a cross-platform toolchain for developing, building, running, and publishing .NET applications.
The .NET CLI is included with the .NET SDK, and now OpenSilver also supports this workflow.

This allows you to create new projects on any platform like Linux, macOS, or Windows, and then use your favorite IDE for development, like VS Code.

### How to install the CLI templates

The .NET CLI has a different, more modern, templating approach than Visual Studio, and OpenSilver provides support for this cross-platform technology.

Simply run the following command in the CLI to install the OpenSilver Templates:

```
dotnet new install OpenSilver.Templates
```

From now on, you will have three new templates available via the CLI on any platform.

You can list the available .NET CLI templates by using the command:

```
dotnet new --list
```

This command will display the pre-installed .NET Core project templates.
The list includes details such as the name of the templates, the short name of the template, default programming language, and the template tags.
You should see three new templates listed among the available .NET templates.

### Create your first OpenSilver project via the CLI

To create your first OpenSilver app, choose the available template you want to use (e.g., WebApp, Business app) and issue the command:

```
dotnet new opensilverapp -n MyProject
```

This will create a new OpenSilver web project called "MyProject" in the current directory.
Remember to use the short name of the template, not the full template name.
The templates will also take care of restoring the necessary NuGet packages from the default repositories.

For more information about the command-line switches, you can run the following command:

```
dotnet new opensilverapp --help
```

### Running and debugging the project

The [OpenSilver extension](#the-visual-studio-code-extension) (version 3.4.2 or later) runs and debugs OpenSilver applications in the browser.

Applications created with the extension already contain a Run/Debug configuration:

1. Open the **Run and Debug** view (**Ctrl+Shift+D**).
2. Select the **OpenSilver** configuration.
3. Press **F5** (**Run > Start Debugging**). To run without the debugger, press **Ctrl+F5**.

The extension builds the solution and starts the development server, waits until it is listening, and opens the application in the browser with the C# debugger attached.
Breakpoints in C# and Visual Basic files are supported.
Stopping the debugger also stops the development server.

For solutions created in another way (for example, with `dotnet new` or in Visual Studio), no setup is needed:

- Press **F5** and select **OpenSilver** when VS Code asks you to choose a debugger, or
- Select **OpenSilver: MyProject.Browser** from the automatic debug configurations in the Run and Debug view.

To make F5 start the application directly, run the **OpenSilver: Add Run/Debug Configuration** command.
It adds the following configuration to `.vscode/launch.json`:

```json
{
    "name": "OpenSilver",
    "type": "opensilver",
    "request": "launch"
}
```

Everything else is computed when debugging starts. You can add these optional properties:

- `project`: the Browser project file, relative to the workspace folder. By default, the Browser project of the solution is used.
- `launchProfile`: the profile in `Properties/launchSettings.json`. By default, the `http` profile is used.
- `browserPath`: the browser executable.

An installed browser is detected automatically. To use a specific browser for all projects, set `Userware.vscode-opensilver.browserPath` in the VS Code settings.

> **Note:** Use the **OpenSilver** configuration rather than the **C#** debugger of the C# Dev Kit. Current versions of the C# Dev Kit fail to start standalone Blazor WebAssembly applications with the error "runtimeconfig.json did not specify a framework" ([microsoft/vscode-dotnettools#3464](https://github.com/microsoft/vscode-dotnettools/issues/3464)).

If you need help, you can contact us at: [https://opensilver.net/contact.aspx](https://opensilver.net/contact.aspx).

## The Visual Studio Code extension

The extension for VS Code can be downloaded from: [https://opensilver.net/download](https://opensilver.net/download).

The Visual Studio Code extension is designed to enhance productivity by simplifying the creation and coding of OpenSilver projects within Visual Studio Code.
The built-in XAML Designer tool simplifies changing the XAML files. The extension includes OpenSilver CLI templates for C#, Visual Basic, and F#, allowing for easy project creation.
Additionally, it offers commands to create new items such as classes and resource files, all within the Visual Studio Code workspace. The extension also includes a powerful XAML UI Designer, allowing developers to visually build XAML pages with ease.

**Note:** In order to create new projects within Visual Studio Code, you need the [OpenSilver CLI Templates package](https://www.nuget.org/packages/OpenSilver.Templates).

### Commands provided

The extension introduces new commands, such as building the solution and creating new project items.
These commands are grouped under the **OpenSilver** category and can be accessed via the command palette.

The available commands are:

- New project items
  - opensilver.newApplication: "Create a new OpenSilver Application"
  - opensilver.newProject: "Add a new OpenSilver Class Library"
  - opensilver.newChildWindow: "Create a new OpenSilver Child Window"
  - opensilver.newUserControl: "Create a new OpenSilver User Control"
  - opensilver.newPage: "Create a new OpenSilver Page"
  - opensilver.newClass: "Create a new Class"
  - opensilver.newResourceFile: "Create a new Resource(.resx) file"
  - opensilver.newXamlResourceDictionary: "Create a new XAML Resource Dictionary file"
- Other
  - opensilver.compileSolution: "Compile the Application"
  - opensilver.showXamlDesigner: "Show the Xaml Designer"
  - opensilver.formatXaml: "Format the XAML file"
  - opensilver.addLaunchConfiguration: "Add Run/Debug Configuration"

### XAML UI Designer

One of the key features of this extension is the XAML UI Designer. This tool provides a visual interface for designing XAML pages, allowing developers to drag and drop components, modify properties, and see immediate previews of their changes. The designer offers support for editing existing XAML files, building new pages from scratch, and ensures all changes are synced directly with the code, improving development efficiency.

![VS Code with OpenSilver UI Designer](/images/how-to-topics/VSCodeDesigner.png "VS Code with OpenSilver UI Designer")

### Create an Application from the homepage

The extension adds a new command button to the Explorer panel homepage.
When you open a new instance of Visual Studio Code, you'll notice a new button labeled "Create OpenSilver Application".
Clicking this button opens the command palette, where you can choose from different templates.

![VS Code Homepage with OpenSilver buttons](/images/how-to-topics/VSCodeHomepage.png "Ability to open or create an OpenSilver application from the homepage")

After selecting a project template, you'll be prompted to enter a solution name and location.
A new solution, compatible with both Visual Studio and Visual Studio Code, will then be created, together with a Run/Debug configuration for [launching it in the browser](#running-and-debugging-the-project).

#### If the "Create OpenSilver Application" button doesn't appear

The button is shown in the Explorer panel only when no folder is open in the current window.
To close the current folder, use **File > Close Folder**.

You can also create a new application at any time from the command palette (**Ctrl+Shift+P**) with the **OpenSilver: Create a new OpenSilver Application** command.

By default, an empty window (no folder open) is trusted. If empty windows open in [Restricted Mode](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust) on your machine (the `security.workspace.trust.emptyWindow` setting is `false`), version 3.4.2 or earlier of the extension doesn't show the button. Update the extension to the latest version.

#### Workspace Trust

You can create new applications in [Restricted Mode](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust).
To work with an existing OpenSilver solution (designer, adding pages, building and debugging), the folder must be trusted.
Click **Restricted Mode** in the status bar (or **Manage** in the banner at the top of the window) to open the Workspace Trust page, then click **Trust**.

![VS Code Workspace Trust page with the Trust button](/images/how-to-topics/VSCodeWorkspaceTrust.png "Click Trust to enable all features of the OpenSilver extension")

## What should I do if I have additional questions?

Please contact us for any questions at: [https://opensilver.net/contact.aspx](https://opensilver.net/contact.aspx).
