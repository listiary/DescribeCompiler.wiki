The `DescribeCompilerCLI.exe` is a command line wrapper around the `DescribeCompilerAPI.dll` library. It is intended to gather settings from the given command line arguments, initiate the parsing process with those settings, output parse information to the console during the process, and save the result/present success or failure message to the user when done.

We have the main `Program` class, and the static class `Messages`. While the `Program` class contains the main logic, the `Messages` class contains all the methods responsible for outputting messages to the user.
  
[[Messages | t-DescribeCompilerCLI.Messages]]  
[[Messages | t-DescribeCompilerCLI.Program]]  