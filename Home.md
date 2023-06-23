TinyPG is a small LL(1) parser generator.

Its main purpose is to generate standalone files allowing the parse an input corresponding to a grammar without any dependancy and to be simple enough for people to modify it for their needs.

It can produce parser code for the input grammar in C#, VB.Net, Java and C++.

## Installation
Release of TinyPG consist of a zip file containing the IDE and the Command Line executables. Just unzip somewhere on your PC. You can add the TinyPGCL directory to the environment variable PATH.

The TinyPGCL.exe file is a command line program allowing to generate source code
The TinyPG.exe is an IDE featuring highlight syntax, code completion and some debugging features.

## Provided Tools
### TinyPG IDE
You can launch the IDE in command line. If you specifiy arguments, a file argument will open this file. If you add the -g (or --generate) argument, the code will be generated from the grammar and the executable will close without opening the IDE.

### TinyPG Command line
The command line executable allows to generate code from grammar on multiple files at once and overriding parameters that are specified in the grammar file.

The syntax is:
`TinyPGCL [options] [grammarFilesList]`

Supported options are:
  * --language: Override the TinyPG's Language attribute
  * --output-path: Override the TinyPG's OutputPath attribute
  * --template-path path: Override the TinyPG's TemplatePath attribute
  * --namespace: Override the TinyPG's Namespace attribute

### VSCode
https://github.com/ultrasuperpingu/TinyPG/tree/main/VSCode/tinypg

## Writing a Grammar
### General structure
A TinyPG grammar file contains:
* Directives:
  * They start with "<%" and ends with "%>"
  * Their name is specified with @Name just after the opening "<%"
  * They contains a list of attributes with the form Name=Value
  * Their value can be specified with a regular or verbatim string, or a code block.
* Rules:
  * They can be optionally tagged with an rule attribute with the following syntax: [AttributeName(parameters)] (braces and parameters are optional)
  * They start with the rule name followed by the rule specification
  * They can be terminal: the rule specification consists in a (verbatim)string containing a regex
  * Or non terminal: the rule specification can be:
    * A concat rule: a sequence a symbols expected (ex: Token1 Token2) (you can see that as a "And" rule)
    * A choice rule: a list of possible rules (ex: Token1 | Token2)  (you can see that as a "Or" rule)
    * An unary operator rule: each symbol can be followed by an unary operator:
      * "?": optional rule = match if the symbol is not present or is present once only
      * "+": once or more rule = match if the symbol is is present once or more
      * "*": any rule = match if the symbol is not present or is is present once or more

### Directives
[[More details|Directives]]

The TinyPG Directive allows to specify the following parameters:
 * Language: c#, cs, csharp, vb, vb.net, vbnet, visualbasic,
 		 java, cpp, c++ (case insensitive). Default is C#.
 * Namespace: The namespace of the generated code. This can't be empty. Default is TinyPG.
 * OutputPath: The directory where the generated files will be produced.
			The default value is the current directory.
			If a relative path is specified, it will be interpretted as relative to the grammar file
 * TemplatePath: The directory where the template files used for generation will be found.
			The default value is language dependant but will be in {ExeFileDir}\Template\{Language}
			If a relative path is specified, it will be interpretted as relative to the grammar file
 * RegexCompiled: For .net languages, specify if the Regex are instanciated with the RegexOption.Compiled option. Default is true.


The Scanner Directive allows to specify the following parameters:
 * Generate: Is the scanner file has to be generated. Default is true.

The Parser Directive allows to specify the following parameters:
 * Generate: Is the parser has to be generated. Default is true.

The ParseTree Directive allows to specify the following parameters:
 * Generate: Is the parser tree file (which contains evaluation code or is the base class for it) has to be generated. Default is true.
 * CustomCode: Custom code to be included in the body of the ParseNode class. Default is "".

The TextHighlighter Directive (not allowed in none .net languages for now) allows to specify the following parameters:
 * Generate: Is the text highlighter file has to be generated. Default is false.

### Writing the rules
#### Terminal Rules
[[More details|Terminal Rules]]
Terminal rules are defined with regular expressions. The syntax is:

`TERMINAL_RULE_NAME -> "MyRegex";`

Here, the name of the terminal rule can be any identifier (that means, starting with a letter or a _ and followed by letters, _ or digits). The regex can be specified by a regular string or a [verbatim string](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/verbatim).

TinyPG will add a regex anchor to match the beginning of the parsed content, so you should not add such anchors (like ^ or \A). If you do, (because Tiny parser will try to not add such an anchor if it is already there), you should know that the scanner use the [Regex.Match(string, int)](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.match?view=net-7.0#system-text-regularexpressions-regex-match(system-string-system-int32)) method. So a ^ or \A anchor will fail in C# and VB, but you can use \G as suggested in the documentation tips.

#### Non-Terminal Rules
TODO
### Customizing Generated Code
TODO: Specify the template files
TODO: Replacement strings
