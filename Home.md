# Scripts.NPP

_A Notepad++ plugin for automating Notepad++ operations with C#-based scripting._

The plugin can be used for simple macro-style operations like programmatically modifying the document content. As well as developing complex full scale plugins that are nothing else but dynamically loaded C# scripts. The plugin comes with the intensive library of samples and the wizard for creating new scripts.

The plugin architecture is based on two major sub-systems. 
- [NotepadPlusPlusPluginPack](https://github.com/kbilsted/NotepadPlusPlusPluginPack.Net)<br>
  Rather brilliant .NET-based hosting solution for Notepad++ plugins. The strongest key point of this solution is that it is the only .NET hosting solution that supports both x86 and x64 distributions of Notepad++.
- [CS-Script](https://github.com/oleg-shilo/cs-script)<br>
  A CLR based scripting system which uses ECMA-compliant C# as a programming language. CS-script allows direct execution of the scripts written in C# without the need to compile them in the assembly.

Additional documentation
- [Scintilla Documentation](https://www.scintilla.org/ScintillaDoc)

--- 
-- This document is still under construction --
  