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
  * Their value can be specified with a regular or [verbatim string](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/verbatim), or a code block.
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

Directives allow to specify some parameters relative to the code generation process.

The main directive is the TinyPG directive:

`<% @TinyPG Language="C++" TemplatePath="MyTemplates" OutputPath="." Namespace="MyNamespace" %>`

The other more important ones are:

`<% @Scanner Generate="True" %>`

`<% @Parser Generate="True" %>`

`<% @ParseTree Generate="True" CustomCode={
	public MyFunction(string test)
	{
		Console.WriteLine(test);
	}
}; HeaderCode="using MyNamespace.SubNamespace;"%>`


### Writing the rules
#### Terminal Rules
[[More details|Terminal Rules]]

Terminal rules are defined with regular expressions. As an example, you can specify identifier or string symbols like this:

`[IgnoreCase] IDENTIFIER -> "[a-z_][a-z0-9]*";`

` [Color(127, 0, 0)] STRING -> """[^""]*""";`


#### Non-Terminal Rules
[[More details|Non-Terminal Rules]]

`MyNonTerminalName -> AnotherNonTerminalZeroOrMoreTimes* AnotherNonTerminalOneOrMoreTimes+ A_TERMINAL_ZERO_OR_ONE? (TERMINAL|OrANonTerminal);`


### Customizing Generated Code
TODO: Specify the template files
TODO: Replacement strings
