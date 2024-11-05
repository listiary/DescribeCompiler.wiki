The Describe Compiler CLI is a text-based app that provides a command line interface for the API compiler, so that users can compile Describe source files on the command line. The app is licensed under the [AGPL v3](https://www.gnu.org/licenses/agpl-3.0) public license, and is currently available only for Windows, utilizing the .Net 8.0. Linux build will probably be available in the near future as well.


## help

```DescribeCompilerCLI help```<br>
```DescribeCompilerCLI -h```<br>

<span style="color:orange">_help [ auto ] | -h [ auto ]_</span><br>

The help command is used to display usage / help message
* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.


## parse-file

```DescribeCompilerCLI parse-file "C:\parse\path\input.ds" "C:\result\path\output.json"```<br>
```input-password="qwertyi" output-password="qwertyo" log-password="qwertyl"```<br>
```language-version=1.0 translator=JSON verbosity=low beautify=true logfile="C:\parse\path\log.txt"```<br>
```censor auto theme=DBLUE```<br>

_parse-file PARSE_PATH RESULT_PATH
[ input-password=INPUT_PASSWORD ][ output-password=OUTPUT_PASSWORD ][ log-password=LOG_PASSWORD ]
[ language-version=&lt;verb&gt; | lang-ver=&lt;verb&gt; ][ translator=(TARGET_LANGUAGE|TRANSLATOR_NAME) ]
[ beautify=&lt;verb&gt; ][ verbosity=&lt;verb&gt; | log-verbosity=&lt;verb&gt; ][ logfile=LOG_PATH | log-file=LOG_PATH ][ theme=&lt;verb&gt; ][ censor ][ auto ]_

The parse-file command is used to parse a single file. First we specify the command - ```parse-file```, followed by the source file to be parsed and the output file path. Anything after that is optional. If the output file path we specify is an existing file, it will be overwritten.

* <span style="color:blue">**_input-password_**</span><br>
The Describe Transpiler Cli v1.0 now supports working with encrypted files. The ```input-password``` is used to provide a password that will be used to decrypt an encrypted source file ('.denc') before trying to parse it (Which will fail if the password is incorrect or if the file has been encrypted with a different tool that uses incompatible encryption algorithm/implementation).

* <span style="color:blue">**_output-password_**</span><br>
The Describe Transpiler Cli v1.0 now supports working with encrypted files. The ```output-password``` is used to provide a password that will be used to encrypt the output file (transpilation result).

* <span style="color:blue">**_log-password_**</span><br>
The Describe Transpiler Cli v1.0 now supports working with encrypted files. The ```log-password``` is used to provide a password that will be used to encrypt the log file as to prevent leaking secret information in the logs, in cases where working with encrypted data and utilizing log files.

* <span style="color:blue">**_language-version_**</span><br>
Can also be written as ```lang-ver```. The ```language-version``` specifies what Describe version to be used as a default. However, if the file to be parsed contains a ```language-version``` directive, this flag will be overwritten. Expected values are - ```0.6``` or ```06```, ```0.7``` or ```07```, ```0.8``` or ```08```, ```0.9``` or ```09```, ```1.0``` or ```10```, ```1.1``` or ```11```. If not specified, the default is Describe v1.0.

* <span style="color:blue">**_translator_**</span><br>
Either the desired output language or the name of the translator to be used. The logic here is simple - each language has a default inbuilt translator for it, and that translator will be used if only the desired output language is specified. Expected values are: for languages - ```JSON```, ```HTML```, ```XML```, ```SQL```; for translator names - ```HTML_PLAIN```, ```HTML_PAGE```, ```XML_PLAIN```, ```SQL_FILEFILL```, ```JSON_BASIC```, ```JSON_LISTIARY```. If not specified, the default is ```HTML_PAGE```.

* <span style="color:blue">**_beautify_**</span><br>
Whether the output should be beautified/formatted with new lines and indentation. The logic behind it is that if you are going to manually work with the transpiled output, you would probably want it in an appropriate format, but if not, the extra whitespace is undesirable as it only bulks up the data. This is supported on per-translator basis, although most translators support this. Expected values are: ```true``` and ```false```. Default is false.

* <span style="color:blue">**_verbosity_**</span><br>
The log verbosity of the app. Same as ```log-verbosity```. ```l``` or ```low``` for low verbosity, ```m``` or ```medium``` for medium verbosity or ```h``` or ```high``` for high verbosity. Low is default.

* <span style="color:blue">**_logfile_**</span><br>
Specifies path of directory or file to output logs to. If not specified, logs will be outputted only to the console, which is the default.

* <span style="color:blue">**_censor_**</span><br>
The censor flag provides a way to cover up some sensitive data. For example, I might have a personal list that is absolutely fine for my use. However, if I need to share it publicly, I might want to edit out some of my private or sensitive information. The censor flag is just a way to do that. The way this works is that users use the ```{sensitive}```, ```{secret}``` and ```{hidden}``` decorators in their describe source code, and when they need to get a censored output, they use the ```censor``` flag. ```{sensitive}``` entries will have every character that is not a whitespace replaced with a question mark. ```{secret}``` and ```{hidden}``` will completely hide the data - ```{secret}``` will produce a random number of black squares and ```{hidden}``` will produce some random-length gibberish text. This is implemented per translator though, and not every translator might support this flag. Currently it is supported only in the inbuilt HTML translators.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


## parse-folder

```DescribeCompilerCLI parse-folder "C:\parse\path\input\" "C:\result\path\output.json"```<br>
```dsonly=true toponly=false onerror=ignore```<br>
```input-password="qwertyi" output-password="qwertyo" log-password="qwertyl"```<br>
```language-version=1.0 translator=JSON verbosity=low beautify=true logfile="C:\parse\path\log.txt"```<br>
```censor auto theme=DBLUE```<br>

_parse-folder PARSE_PATH RESULT_PATH
[ dsonly=&lt;verb&gt; ][ toponly=&lt;verb&gt; ][ onerror=&lt;verb&gt; ]
[ input-password=INPUT_PASSWORD ][ output-password=OUTPUT_PASSWORD ][ log-password=LOG_PASSWORD ]
[ language-version=&lt;verb&gt; | lang-ver=&lt;verb&gt; ][ translator=(TARGET_LANGUAGE | TRANSLATOR_NAME) ]
[ beautify=&lt;verb&gt; ][ verbosity=&lt;verb&gt; | log-verbosity=&lt;verb&gt; ]
[ logfile=LOG_PATH | log-file=LOG_PATH ][ theme=&lt;verb&gt; ][ censor ][ auto ]_

The parse-folder command is used to parse a directory full of Describe source files (.ds files). First we specify the command, followed by the source directory to be parsed and the output file path. Anything after that is optional.

* <span style="color:blue">**_dsonly_**</span><br>
Whether to omit files that are not Describe source files (.DS). ```true``` or ```false```. Default is true.

* <span style="color:blue">**_toponly_**</span><br>
Whether to parse files in child directories or not. ```true``` or ```false```. Default is false.

* <span style="color:blue">**_onerror_**</span><br>
What to do when there is an error in source code. ```stop``` or ```ignore```. Default is stop.

* <span style="color:blue">**_input-password_**</span><br>
The Describe Transpiler Cli v1.0 now supports working with encrypted files. The ```input-password``` is used to provide a password that will be used to decrypt encrypted source files (with the file extention '.denc') before trying to parse them (Which will fail if the password is incorrect or if the file has been encrypted with a different tool that uses incompatible encryption algorithm/implementation).

* <span style="color:blue">**_output-password_**</span><br>
The Describe Transpiler Cli v1.0 now supports working with encrypted files. The ```output-password``` is used to provide a password that will be used to encrypt the output file (transpilation result).

* <span style="color:blue">**_log-password_**</span><br>
The Describe Transpiler Cli v1.0 now supports working with encrypted files. The ```log-password``` is used to provide a password that will be used to encrypt the log file as to prevent leaking secret information in the logs, in cases where working with encrypted data and utilizing log files.

* <span style="color:blue">**_language-version_**</span><br>
Can also be written as ```lang-ver```. The ```language-version``` specifies what Describe version to be used as a default. However, if the file to be parsed contains a ```language-version``` directive, this flag will be overwritten. Expected values are - ```0.6``` or ```06```, ```0.7``` or ```07```, ```0.8``` or ```08```, ```0.9``` or ```09```, ```1.0``` or ```10```, ```1.1``` or ```11```. If not specified, the default is Describe v1.0.

* <span style="color:blue">**_translator_**</span><br>
Either the desired output language or the name of the translator to be used. The logic here is simple - each language has a default inbuilt translator for it, and that translator will be used if only the desired output language is specified. Expected values are: for languages - ```JSON```, ```HTML```, ```XML```, ```SQL```; for translator names - ```HTML_PLAIN```, ```HTML_PAGE```, ```XML_PLAIN```, ```SQL_FILEFILL```, ```JSON_BASIC```, ```JSON_LISTIARY```. If not specified, the default is ```HTML_PAGE```.

* <span style="color:blue">**_beautify_**</span><br>
Whether the output should be beautified/formatted with new lines and indentation. The logic behind it is that if you are going to manually work with the transpiled output, you would probably want it in an appropriate format, but if not, the extra whitespace is undesirable as it only bulks up the data. This is supported on per-translator basis, although most translators support this. Expected values are: ```true``` and ```false```. Default is false.

* <span style="color:blue">**_verbosity_**</span><br>
The log verbosity of the app. Same as ```log-verbosity```. ```l``` or ```low``` for low verbosity, ```m``` or ```medium``` for medium verbosity or ```h``` or ```high``` for high verbosity. Low is default.

* <span style="color:blue">**_logfile_**</span><br>
Specifies path of directory or file to output logs to. If not specified, logs will be outputted only to the console, which is the default.

* <span style="color:blue">**_censor_**</span><br>
The censor flag provides a way to cover up some sensitive data. For example, I might have a personal list that is absolutely fine for my use. However, if I need to share it publicly, I might want to edit out some of my private or sensitive information. The censor flag is just a way to do that. The way this works is that users use the ```{sensitive}```, ```{secret}``` and ```{hidden}``` decorators in their describe source code, and when they need to get a censored output, they use the ```censor``` flag. ```{sensitive}``` entries will have every character that is not a whitespace replaced with a question mark. ```{secret}``` and ```{hidden}``` will completely hide the data - ```{secret}``` will produce a random number of black squares and ```{hidden}``` will produce some random-length gibberish text. This is implemented per translator though, and not every translator might support this flag. Currently it is supported only in the inbuilt HTML translators.

* <span style="color:blue">**_auto_**</span><br>
The auto flag specifies that the tool is being invoked from a script or a tool. Essentially it removes stuff like changing console colors and prompts like ```Press any key to exit.```, as those can break or complicate automated scripts and tools.

* <span style="color:blue">**_theme_**</span><br>
The CLI Transpiler now supports different color themes, via this flag. Expected values are: ```DBLUE```, ```LBLUE```, ```GREEN```, ```PASTEL```, ```EARTH```, ```CONTRAST```, ```DEFAULT```, ```VIOLET``` and ```CYAN```.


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