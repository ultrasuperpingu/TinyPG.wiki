Terminal rules are defined with regular expressions.

`TerminalRuleName -> regex;`

The name of the terminal rule can be any identifier (that means, starting with a letter or a _ and followed by letters, _ or digits). But by convention, it is recommanded to use upper cas only to reference terminal symbols.

The regex can be specified by a regular string or a [verbatim string](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/verbatim).

As an example of regular string regex specification, an identifier terminal rule can be defined with:

`IDENTIFIER -> "[a-zA-Z_][a-zA-Z0-9_]*";`

And an identifier surrounded (as an example of verbatim string define) by brackets can be defined with:

`SQUARE_BRACKET_IDENTIFIER -> @"\[[a-zA-Z_][a-zA-Z0-9_]*\]";`

The same definition with a regular string would have been:

`SQUARE_BRACKET_IDENTIFIER -> "\\[[a-zA-Z_][a-zA-Z0-9_]*\\]";`

TinyPG will add a regex anchor to match the beginning of the parsed content, so you should not add such anchors (like ^ or \A). If you do, (because Tiny parser will try to not add such an anchor if it is already there), you should know that the scanner use the [Regex.Match(string, int)](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.match?view=net-7.0#system-text-regularexpressions-regex-match(system-string-system-int32)) method. So a ^ or \A anchor will fail in C# and VB, but you can use \G as suggested in the documentation tips.

Terminal Rules can have attributes specified by square brackets like in:

`[MyAttribute] IDENTIFIER -> "[a-zA-Z_][a-zA-Z0-9_]*";`

or

`[MyAttribute("some", "parameters", 5)] IDENTIFIER -> "[a-zA-Z_][a-zA-Z0-9_]*";`

The attributes parameters can be of type:
 - string literal (ex: "my string")
 - verbatim string literal (ex: @"""my string""")
 - integer (ex: 12)
 - hex integer(ex: 0x1215AF (3 bytes))
 - float (ex: 3.14)

The available attributes are:
 - `[IgnoreCase]`: the regex will ignore the case
 - `[Skip]`: if found, the token will be skipped and won't have to be referenced in non terminal tokens
 - `[Color(R,G,B)]`: the color of the token in the input window while this token is parsed. It's also the color used in the generated Text Highlighter.

