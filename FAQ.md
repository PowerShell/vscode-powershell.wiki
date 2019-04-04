Here are answers to some of the common asked questions about the PowerShell extension for Visual Studio Code:

**Q. The syntax colorization of parts of my PowerShell do not seem correct. Where do I file an issue about this?**<br>
A. The syntax colorization for PowerShell is provided by the [EditorSyntax](https://github.com/PowerShell/editorsyntax) project on GitHub.  Please file issues related to syntax colorization on that project. 

**Q. I see incorrect code style warnings/problems. Where to report them?**<br>
A. If the warning message starts with `[PSScriptAnalyzer]`, then please report it in the PSScriptAnalyzer repo [here](https://github.com/PowerShell/PSScriptAnalyzer/issues/new).

**Q. How come PSReadline features like history recall don't work in the PowerShell Integrated Console.**<br>
A. Integration of PSReadline into the PowerShell Integrated Console is currently being worked on.

**Q. How do I debug my PowerShell script**<br>
A. This topic is best covered in the following two Scripting Guys blog posts: [Debugging PowerShell script in Visual Studio Code – Part 1](https://blogs.technet.microsoft.com/heyscriptingguy/2017/02/06/debugging-powershell-script-in-visual-studio-code-part-1/) and [Part 2](https://blogs.technet.microsoft.com/heyscriptingguy/2017/02/13/debugging-powershell-script-in-visual-studio-code-part-2/)

**Q. How to enable Verbose Logging ?**<br>
A. To enable verbose logging open user settings (To open user settings, open the command palette and type `user settings`). Once your settings are open, search for `powershell.developer.editorServicesLogLevel` setting and set it to verbose.

**Q. Why is my window (Get-Credential, Connect-MsolService, Connect-AzAccount, Connect-AzureAd, etc) not appearing?**<br>
A. Due to an [issue](https://github.com/Microsoft/vscode/issues/42356) in electron, windows spawned by Visual Studio Code do not appear above Visual Studio Code.