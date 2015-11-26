Welcome to JinyParser WIKI
==

# What is JinyParser
**JinyParser** is a PEG / Packrat parser. That mean it is a parser based on a top down (recursive) optimized algorithm.
Its grammar formulation is based on an **Object Oriented Combinatoric Framework**. We will see an example on this following page. So it does not requires any external **BNF** formulation and save an extra grammar compilation compared to classic Parsers like Bison or Antler. It neither implement a **Functional Combinatoric Framework** like in Parsec or JParser, because **Object Oriented** is best suited to **Object Oriented** languages like Java.

# Features
* Optimized PEG, packrat algorithm
* Lexer less, to support legacy languages like Cobol
* Object Oriented Combinatoric Framework (no BNF), an elegant and expressive way to write language grammar
* Both LL and LR grammar support (overcome the classical LL parsers grammar limits, like `E -> E + E | Num`)
* Grammar sementic analysis to prevent common errors
* Smart and simpler way to build the Abstract Syntax Tree
* Two type of AST support: weak typed composite and strong typed one
* Possibility to compile the grammar to a .jar library, for minimal footprint, maximum speed and embedability
* Full support of Android (Jdk6 in interpretation and compilation mode)

# Ten minutes tutorial
## Goal
Create a simple mathematical expression interpreter; in another words, a calculator that accepts a string expression as input.
## Abstract
We will use a simple grammar that compute expressions together in a first time.
Afterward we will use visitor to execute it and launch the calculation.

## How to
### Defining the grammar
Our grammar will be the following:
```
Digit ::= [0-9]
Number ::= (Digit)+ # one or more digits
Expr ::= Expr ('+' | '-') Expr # With level of operation
	   | Expr ('*' | '/') Expr
	   | Number
	   | '(' Expr ')' # Parenthesis to invert precedence level
```
> Notice that the order of the operator in this expression will determin the precedence level of operators. See [Wikipedia - Order of operations](https://en.wikipedia.org/wiki/Order_of_operations#Programming_languages) and don't forget to invert the order of the table in **JinyParser**.

### First step - Define the Lexem types
We will now write it in Java with **JinyParser**

Lexem types are needed for distinguish the kind of lexem found in the source code. In a lexer less parser like **JinyParser**, it is not compulsory, however it will be usefull in the future for syntax coloring.
``` java
public static final LexemType NUMBER = new LexemType("number");
public static final LexemType OPERATOR = new LexemType("operator");
```

> **Note:** The library provides some default lexem types:

> - `LexemType.NONE`,
> - `LexemType.SYMBOL`,
> - `LexemType.SEPARATOR`.

### Second step - Define the Lexer

Now, we will define the lexer we need.

``` java
// lexer
LexemCreator lexLParent = lexem(LexemType.SYMBOL, word("("));
LexemCreator lexRParent = lexem(LexemType.SYMBOL, word(")"));
LexemCreator lexNum = lexem(NUMBER, oneOrMore(charIn('0', '9')));
LexemCreator lexAdd = lexem(OPERATOR, word("+"));
LexemCreator lexSub = lexem(OPERATOR, word("-"));
LexemCreator lexMult = lexem(OPERATOR, word("*"));
LexemCreator lexDiv = lexem(OPERATOR, word("/"));
```

All lexem are created the same way; `word` will test id the currents characters in the source code are equals to the atempted word.
`charIn` will test if the current character is in a range or an enumeration of characters.
If these tests are OK, a lexem (defined by a type) is created on an internal stack for future use.

> **Note:** The lexems are mandatory for parser. They will be consumes by the AST creation.

### Third step - Define the terminal symbol productions

In this step we will define the 

``` java
GrammarElement number = terminal("number", lexNum);
GrammarElement hiOp = terminal("hiOp", choice(lexAdd, lexSub));
GrammarElement lowOp = terminal("lowOp", choice(lexMult, lexDiv));
```

The choice grammar node indicates to the parser to choose between several sub grammar expressions.
For example `choice(lexAdd, lexSub)`, writted `('+' | '-')` in BNF, will first test lexAdd and if not satisfied, test lexSub.
The order of the tests are inherited by the PEG nature of the parser. When one of the sub grammar is satisfied, parsing will continue with the selected element.

### Fourth step - Define the non terminal symbol productions

This is the last step necessary for parsing.
Non terminal will product nodes in the resulting AST. That's why they will be the most complicated one (reasonably for sure).

First of all we will create a recursive grammar node.
It is the only way to gives the ability to the grammar to loop recursivelly to itself
``` java
Recursive expr = recursive("expr");
```

Afterward we will write the grammar in the same way of the previous BNF.
``` java
expr.setGrammar(
		choice(
				nonTerminal("hiOperation", sequence(create(expr), aggregate(hiOp), aggregate(expr))), 		// E ::= E ('+' | '-') E
				nonTerminal("lowOperation", sequence(create(expr), aggregate(lowOp), aggregate(expr))),		//     | E ('*' | '/') E
                number,																						//     | Number
                sequence(leftParenthesis, expr, rightParenthesis)											//     | '(' E ')'
        )
);
```

> **Note:** to construct a nonTerminal AST node you will need syntaxes: `nonTerminal`, `create` and `aggregate`.

> - `nonTerminal` will create a temporary non-terminal AST node beside the principale AST stack.
> - `create` will put the non-terminal AST to the principale stack.
> - `aggregate` will aggregate to the non-terminal. That's the way the AST tree structure is created. Terminals and Non-terminals are pushed on a stack. When the aggregate node is encountered, the last two nodes are pop from the stack and aggregated together. Afterward, the result is pushed again on the stack.

### Last step - Put visitors

All non-terminal


Now we will process the grammar. **JinyParser** will apply a semantic analysis, check and transform the grammar to an executable one.

``` java
// process
return expr.process();
```