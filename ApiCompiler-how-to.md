The Describe Compiler API is a software library, containing the de-facto compiler for the Describe Markup Language, as well as some translators for different target languages . It is a .Net dll that targets .Net 8.0 and is licensed under the [AGPL v3](https://www.gnu.org/licenses/agpl-3.0) public license.

### Оverview
The actual Describe Compiler is a class ```DescribeCompiler``` in the ```DescribeTranspiler``` namespace. The ```DescribeCompiler``` takes ```Action<string>``` log handlers to log data, so the first thing we probably want to do is to create one or a few log-handler methods, or we will not be able to see any output from our compiler. After that, we create the ```DescribeCompiler``` class and pass the handlers in the constructor (we can also set the handlers later). Next, we set up some settings of the compiler, if needed. All that done, we are now ready to compile Describe source code. 

### Examples
The Describe Compiler is very straight-forward to implement.  
A list of few chosen examples follows:

[[ Folder - Unfold - Html Page |Example-1]]  
[[ File - Unfold - Json document |Example-2]]  
[[ String Array - Multiple Unfolds - Multiple Xml documents |Example-3]]  
[[ String Array - Multiple Unfolds - Multiple Xml documents (with filenames) |Example-4]]  
[[ String - Abstract Syntax Tree |Example-5]]  


## Links
[[Describe Compilation | https://github.com/viktorchernev/DescribeCompiler/wiki/Compiler-how-to]]  
[[Use the CLI version | https://github.com/viktorchernev/DescribeCompiler/wiki/CliCompiler-how-to]]  
[[Use the AWS version | https://github.com/viktorchernev/DescribeCompiler/wiki/AwsCompiler-how-to]]  