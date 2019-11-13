# Npp Scripts - Notepad++ Automation Scripts

_A Notepad++ plugin for automating Notepad++ operations with C#-based scripting._

The plugin can be used for simple macro-style operations like programmatically modifying the document content. As well as developing complex full scale plugins that are nothing else but dynamically loaded C# scripts. The plugin comes with the intensive library of samples and the wizard for creating new scripts.

The plugin architecture is based on two major sub-systems. 
- [NotepadPlusPlusPluginPack](https://github.com/kbilsted/NotepadPlusPlusPluginPack.Net)<br>
  Rather brilliant .NET-based hosting solution for Notepad++ plugins. The strongest key point of this solution is that it is the only .NET hosting solution that supports both x86 and x64 distributions of Notepad++.
- [CS-Script](https://github.com/oleg-shilo/cs-script)<br>
  A CLR based scripting system which uses ECMA-compliant C# as a programming language. CS-script allows direct execution of the scripts written in C# without the need to compile them in the assembly.

Additional documentation
- [Scintilla Documentation](https://www.scintilla.org/ScintillaDoc)

# Installation
You can install the plugin from the _Plugins Admin_ panel. It will be there under the name "NppScripts". 

If for whatever reason the plugin is not available there you can always install it manually from the package found in [Releases](https://github.com/oleg-shilo/scripts.npp/releases) page. Just unpack the content of the NppScripts.zip in the Notepad++ plugin directory and you are done.

# Usage
The easiest way of exploring the plugin functionality is to brows the samples library. You can access via Script Manager from Notepad++ menu: 'Plugins'->'Automation Scripts'->'Script Manager'. The names of the scripts reflect their nature. You can run the selected script and see its effect. You can modify the script and run it without immediately.

![](https://raw.githubusercontent.com/oleg-shilo/scripts.npp/master/src/wiki_images/samples.png)

--- 
-- This document is still under construction --
  