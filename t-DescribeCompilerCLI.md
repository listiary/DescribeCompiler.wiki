The `DescribeCompilerCLI.exe` is a command line wrapper around the `DescribeCompilerAPI.dll` library. It is intended to gather settings from the given command line arguments, initiate the parsing process with those settings, output parse information to the console during the process, and save the result/present success or failure message to the user when done.

We have the main `Program` class, and the static class `Messages`. While the `Program` class contains the main logic, the `Messages` class contains all the methods responsible for outputting messages to the user.


## Program
	
We have 4 distinct regions (for a lack or a better word) here - 1) SETTINGS, 2) MAIN METHOD, 3) READ METHODS and 4) FUNCTIONAL METHODS. 
		
### MAIN METHOD: 
MAIN METHOD is the entry point for the console app and the main actor here, as it is with any console app. It presets the console (size, colors, etc.) and deals with the command line arguments by calling the appropriate methods for each argument from 3) the READ METHODS. Those methods read the command line argument values and populate 1) the SETTINGS. Then, if there are no errors, an appropriate action is taken by calling one of 4) the FUNCTIONAL METHODS. Those methods represent actions that the app does, like externalizing templates or compiling source code documents.
  	
### SETTINGS:
**bool isInputDir** - indicates wether the input path is a directory of files or a single file.  
**bool isOutputDir** - indicates wether the output path is a directory of files or a single file.  
**string input** - the path of a file or folder to parse. If isInputDir is true, we will be calling parser.ParseFolder, otherwise we will be calling parser.ParseFile.  
**string output** - the path to output to. Exactly how it is used will depend on the template used and other  
**LogVerbosity verbosity** - output verbosity for the parser. Default is LogVerbosity.Low  
**string templateName** - the template to use. Default is null, in which case the parser will use its default template.  
  
### READ METHODS:  
**bool readInputArgument(string arg, int argindex)** - sets input and isInputDir, if arg is valid, or shows error otherwise  
**bool readOutputArgument(string arg, int argindex)** - sets output and isOutputDir, if arg is valid, or shows error otherwise  
**bool readVerbosityArgument(string arg, int argindex)** - sets verbosity, if arg is valid, or shows error otherwise  
**bool readTemplateArgument(string arg, int argindex)** - sets templateName, if arg is valid, or shows error otherwise  
  
### FUNCTIONAL METHODS:  
**bool extTemplates()** - externalize the set of inbuilt templates  
**bool compile()** - compile source code.  