Debugging FreeMarker Language Server
===========================

The [FreeMarker Language Server](https://github.com/angelozerr/freemarker-languageserver) is written in Java. This section explains how to debug with breakpoint the FreeMarker Language Server with LSP4E.

# Import project

Clone the [FreeMarker Language Server](https://github.com/angelozerr/freemarker-languageserver) and import the project as `Maven Project` in the Eclipse where [lsp4e-freemarker](https://github.com/angelozerr/lsp4e-freemarke) is installed.

![Import Project](images/DebugFreemarkerLS_ImportProject.png)

# Create Launch

Create launch by running the `freemarker.ext.languageserver.FreemarkerServerStdioLauncher` class (in Run or debug mode, it's the same thing):

![Create Launch](images/DebugFreemarkerLS_CreateLaunch.png)

Stop the launch `FreemarkerServerStdioLauncher`.

# Bind Launch with FreeMarker content type 

In the `Window / Preferences` /  `Language Servers`, disable the `Freemarker Language Server`:

![Disable Server](images/DebugFreemarkerLS_DisableFMLServer.png)

Click on `Add..` button to bind the `FreeMarker` content type with the `launch`.

Associate the `FreeMarker` content type (left list) with the created Java Application `launch` (right list) and select the `debug` (combo on the bottom)

![Assocoiation](images/DebugFreemarkerLS_AssociateFMWithLaunch.png)

You should have that:

![Debug launch](images/DebugFreemarkerLS_FMLanguageServerLaunch.png)

# Debug in action

At this step you can now debug the [FreeMarker Language Server](https://github.com/angelozerr/freemarker-languageserver), but don't set breakpoint before the `initialize` step otherwise you the LSP4E will freeze in few minutes before setting the breakpoint (it seems that it's because of several call of LanguageServerWrapper#getServerCapabilities which does getInitializedServer().get(10, TimeUnit.SECONDS)

For instance you can set a breakpoint in the didChange method of FreemarkerTextDocumentService (call when text changed).

Open an ftl file and do some change in the editor, the Java debuggeur should stop of your breakpoint:

![Breakpoint debug](images/DebugFreemarkerLS_Breakpoint.png)