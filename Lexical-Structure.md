This chapter specifies the lexical structure of YASPL programming language.

### Unicode
Programs are written using **Unicode** character set. Information about this character set and its associated character  encodings may be found at _http://www.unicode.org/_.  The precise version of Unicode used by a given release is specified in the documentation of the class _Character_ (because the lexical analyzer is generated using **JFlex**).

### Lexical Translation
A raw Unicode character stream is translated into a sequence of tokens, following the regular definition described into the _lexer.jflex_ file.

### Line Terminators
Yaspl compiler divide the terminators into three types:
1. the ASCII LF character. 
2. the ASCII CR character.
3. the ASCII CR character followed by the ASCII LF character.

### Input Elements and Tokens

The input characters and line terminators are reduced in the following input elements.
1. White Space
2. Comment
3. Token

**Token:**
1. Keyword
2. Identifier
3. Literal
4. Operator
5. Separator

### Comments
there are two kind of comments:

**//text**

An end of line comment. All text after the sequence is ignored by the compiler.

**/*text*/**

A traditional comment. All text within the **/*** and ***/** is ignored by the compiler.

### Identifiers
the identifiers follow the java's identifier convention name.

### Keywords
There are 11 reserved words used as keywords and cannot be used as identifiers.

head, start, if, then, do, while, else, def, int, string, bool, double.

### Literals
A literal is a source that represent a primitive type.

**Literals**

1. IntegerLiteral
2. DoubleLiteral
3. StringLiteral
4. BooleanLiteral

These literal are a semplification of the java's literal. For example there isn't the octacl or hexadecimal representation.

### Separators
There are 6 separators available

**(**, **)**, **{**, **}**, **;**, **:**, **,**.

### Operators
There are 14 operators available.

+, -, *, /, ->, <-, >, <, >=, <=, ==, not, &&, ||

 



