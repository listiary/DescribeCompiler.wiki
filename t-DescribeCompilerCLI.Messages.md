## Messages  
  
_We have 3 distinct regions (for a lack or a better word) here - 1) PRESET METHODS, 2) ERROR HANDLING METHODS and 3) LOG METHODS_  
  
### PRESET METHODS:  
**presetConsole()** - sets console dimensions and colors  
**printLogo3(ConsoleColor logoColor)** - outputs the ASCII art logo with 3 dashes for shadow  
**printLogo3()** - outputs the ASCII art logo with 3 dashes for shadow, using the default color for text  
**printLogo2(ConsoleColor logoColor)** - outputs the ASCII art logo with 2 dashes for shadow  
**printLogo2()** - outputs the ASCII art logo with 2 dashes for shadow, using the default color for text  
**printLogo3Bicolor(ConsoleColor colorA, ConsoleColor colorB)** - outputs the ASCII art logo with 2 dashes for shadow in 2 alternating colors  
**printLogo3Bicolor()** - outputs the ASCII art logo with 2 dashes for shadow in 2 alternating colors, using the default color for text and the default color for info    
  
### PRESET METHODS - THEMES:  
**SetDefaultTheme()** - sets default color theme  
**SetVioletTheme()** - sets white/violet color theme  
**SetCyanTheme()** - sets cyan/violet color theme  
**SetLightBlueTheme()** - sets light blue/white color theme  
**SetDarkBlueTheme()** - sets dark blue/dark gray color theme  
  
### ERROR HANDLING METHODS:
**printExtTemplatesSuccess()** - outputs message saying that ext command was successfully completed  
**printHelpMessage()** - outputs the help message/usage data  
  
_All the error messages below show "Press any key to exit" message and wait for user input._  
  
**printNoArgumentsError()** - outputs error message saying "No arguments or invalid argument count" and shows usage data  
**printArgumentError(string arg, int argIndex)** - outputs error message saying "Invalid argument <ARG_INDEX> - "<ARG>"" and shows usage data  
**printArgumentError(string arg, int argIndex, string message)** - outputs error message saying "Invalid argument <ARG_INDEX> - "<ARG>" - <MESSAGE>" and shows usage data  
**printFatalError(string message)** - outputs error message saying that a fatal error has occured  
  
### LOG METHODS:  
  
_Log methods listed below are passed to the parser as log event handlers and are called possibly many times during the parsing process, depending on the log verbosity level the parser is set to._
    
**ConsoleLog(string text)** - output text to the console  
**ConsoleLogInfo(string text)** - output text with specific color (and possibly prefixes/suffixes) to the console  
**ConsoleLogError(string text)** - output text with specific color (and possibly prefixes/suffixes) to the console  
**ConsoleLogParseInfo(string text)** - output text with specific color (and possibly prefixes/suffixes) to the console