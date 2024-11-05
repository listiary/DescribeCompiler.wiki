The Describe Compiler CLI is a text-based app that provides a command line interface for the API compiler, so that users can compile Describe source files on the command line. The app is licensed under the [AGPL v3](https://www.gnu.org/licenses/agpl-3.0) public license, and is currently available only for Windows, utilizing the .Net 8.0. Linux build will probably be available in the near future as well.

_A list of commands:_

[[help| https://github.com/viktorchernev/DescribeCompiler/wiki/CliCompiler-how-to---help]]  
[[parse-file| https://github.com/viktorchernev/DescribeCompiler/wiki/CliCompiler-how-to---parse-file]]  
[[parse-folder| https://github.com/viktorchernev/DescribeCompiler/wiki/CliCompiler-how-to---parse-folder]]  




## encrypt-file

```DescribeCompilerCLI encrypt-file "C:\parse\path\input\input.ds" "C:\result\path\input\input.denc"```<br>
```password="qwerty123" auto```<br>

_encrypt-file PLAIN_PATH ENCRYPTED_PATH password=PASSWORD
[ auto ][ theme=&lt;verb&gt; ]_

The encrypt-file command is used to, well, encrypt a file. First we specify the command, followed by the source file to be encrypted and the output file path, that should end with ".denc" file extension, if we plan on parsing the file. Anything after that is optional. (Input and Output paths cannot be the same)

* <span style="color:blue">**_password_**</span><br>
The  password that will be used to encrypt the file.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


## decrypt-file

```DescribeCompilerCLI decrypt-file "C:\parse\path\input\input.denc" "C:\result\path\input\input.ds"```<br>
```password="qwerty123" auto```<br>

_decrypt-file ENCRYPTED_PATH PLAIN_PATH password=PASSWORD
[ auto ][ theme=&lt;verb&gt; ]_

The decrypt-file command is used to, well, decrypt a file. First we specify the command, followed by the source file to be decrypted and the output file path, that should end with ".ds" file extension, if we plan on parsing the file. Anything after that is optional. (Input and Output paths cannot be the same)

* <span style="color:blue">**_password_**</span><br>
The  password that will be used to decrypt the file.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


## recrypt-file

```DescribeCompilerCLI recrypt-file "C:\parse\path\input\input.denc" "C:\result\path\input\input-changed-password.denc"```<br>
```password="qwerty123" auto```<br>

_recrypt-file ENCRYPTED_PATH PLAIN_PATH password=PASSWORD
[ auto ][ theme=&lt;verb&gt; ]_

The recrypt-file command is used to change the password of an encrypted describe source file - '.denc'. First we specify the command, followed by the source file to be recrypted and the output file path, that should end with ".denc" file extension, if we plan on parsing the file. Anything after that is optional. (Input and Output paths cannot be the same)

* <span style="color:blue">**_password_**</span><br>
The  password that will be used to recrypt the file.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


## encrypt-folder

```DescribeCompilerCLI encrypt-folder "C:\parse\path\input\" "C:\result\path\output\"```<br>
```password="qwerty123" auto```<br>

_encrypt-file PLAIN_PATH ENCRYPTED_PATH password=PASSWORD
[ auto ][ theme=&lt;verb&gt; ]_

The encrypt-folder command is used to encrypt a folder full of Describe source files - '.ds'. First we specify the command, followed by the source folder to be encrypted and the output folder path, that will contain the encrypted files. Anything after that is optional. (Input and Output paths cannot be the same)

* <span style="color:blue">**_password_**</span><br>
The  password that will be used to encrypt the files.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


## decrypt-folder

```DescribeCompilerCLI decrypt-folder "C:\parse\path\encrypted\" "C:\result\path\plain\"```<br>
```password="qwerty123" auto```<br>

_decrypt-folder ENCRYPTED_PATH PLAIN_PATH password=PASSWORD
[ auto ][ theme=&lt;verb&gt; ]_

The decrypt-folder command is used to decrypt a folder full of encrypted Describe source files '.denc' to a folder of plaintext describe source files - '.ds'. First we specify the command, followed by the folder to be decrypted and the output folder path. Anything after that is optional. (Input and Output paths cannot be the same)

* <span style="color:blue">**_password_**</span><br>
The  password that will be used to decrypt the files.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


## recrypt-folder

```DescribeCompilerCLI recrypt-folder "C:\parse\path\input\input.denc" "C:\result\path\input\input-changed-password.denc"```<br>
```password="qwerty123" auto```<br>

_recrypt-folder ENCRYPTED_PATH PLAIN_PATH password=PASSWORD
[ auto ][ theme=&lt;verb&gt; ]_

The recrypt-folder command is used to change the password of many encrypted describe source files in a folder - '.denc'. First we specify the command, followed by the source folder to be recrypted and the output folder path. Anything after that is optional. (Input and Output paths cannot be the same)

* <span style="color:blue">**_password_**</span><br>
The  password that will be used to recrypt the file.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


## Links
[[Describe Compilation | https://github.com/viktorchernev/DescribeCompiler/wiki/Compiler-how-to]]  
[[Use the API version | https://github.com/viktorchernev/DescribeCompiler/wiki/ApiCompiler-how-to]]  
[[Use the AWS version | https://github.com/viktorchernev/DescribeCompiler/wiki/AwsCompiler-how-to]]  