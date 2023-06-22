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