# Ten minutes tutorial

## Goal
Create a simple mathematical expression interpreter; in another words, a calculator that accepts a string expression as input.
## Abstract
We will use a simple grammar that compute expressions together in a first time.
Afterward we will use visitor to execute it and launch the calculation.

## How to
### Defining the grammar
Our grammar will be the following:
``` java
Digit ::= [0-9]
Number ::= (Digit)+ // one or more digits
Expr ::= Expr ('+' | '-') Expr // With level of operation
	   | Expr ('*' | '/') Expr
	   | Number
	   | '(' Expr ')' // Parenthesis to invert precedence level
```
> Notice that the order of the operator in this expression will determine the precedence level of operators. See [Wikipedia - Order of operations](https://en.wikipedia.org/wiki/Order_of_operations#Programming_languages) and don't forget to invert the order of the table in **JinyParser**.

### First step - Define the Lexem types
We will now write it in Java with **JinyParser**

Lexem types are needed for distinguish the kind of lexem found in the source code. In a lexer less parser like **JinyParser**, it is not compulsory, however it will be useful in the future for syntax coloring.
``` java
public static final LexemType NUMBER = new LexemType("number");
public static final LexemType OPERATOR = new LexemType("operator");
```

> **Note:** The library provides some default lexem types:

> - `LexemType.NONE`
> - `LexemType.SYMBOL`
> - `LexemType.SEPARATOR`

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

All lexem are created the same way; `word` will test id the currents characters in the source code are equals to the attempted word.
`charIn` will test if the current character is in a range or an enumeration of characters.
If these tests are OK, a lexem (defined by a type) is created on an internal stack for future use.

> **Note:** The lexems are mandatory for parser. They will be consumes by the AST creation.

### Third step - Define the terminal symbol productions

In this step we will define the 

``` java
GrammarElement number = terminal("number", lexNum);
GrammarElement addOp = terminal("addOp", lexAdd);
GrammarElement subOp = terminal("minusOp", lexSub);
GrammarElement multOp = terminal("multOp", lexMult);
GrammarElement divOp = terminal("divOp", lexDiv);
```

The choice grammar node indicates to the parser to choose between several sub grammar expressions.
For example `choice(lexAdd, lexSub)`, writted `('+' | '-')` in BNF, will first test lexAdd and if not satisfied, test lexSub.
The order of the tests are inherited by the PEG nature of the parser. When one of the sub grammar is satisfied, parsing will continue with the selected element.

### Fourth step - Define the non terminal symbol productions

This is the last step necessary for parsing.
Non terminal will product nodes in the resulting AST. That's why they will be the most complicated one (reasonably for sure).

First of all we will create a recursive grammar node.
It is the only way to gives the ability to the grammar to loop recursively to itself
``` java
Recursive expr = recursive("expr");
```

Afterward we will write the grammar in the same way of the previous BNF.
``` java
		expr.setGrammar(
				choice(
						nonTerminal("hiOperation", sequence(create(expr), aggregate(choice(addOp, subOp)), aggregate(expr))), 		// E ::= E ('+' | '-') E
						nonTerminal("lowOperation", sequence(create(expr), aggregate(choice(multOp, divOp)), aggregate(expr))),		//     | E ('*' | '/') Edetermin
						number,																						                //     | Number
						sequence(lexLParent, expr, lexRParent)											                            //     | '(' E ')'
				)
		);
```

> **Note:** to construct a nonTerminal AST node you will need syntax: `nonTerminal`, `create` and `aggregate`.

> - `nonTerminal` will create a temporary non-terminal AST node beside the main AST stack.
> - `create` will put the non-terminal AST to the main stack.
> - `aggregate` will aggregate to the non-terminal. That's the way the AST tree structure is created. Terminals and Non-terminals are pushed on a stack. When the aggregate node is encountered, the last two nodes are pop from the stack and aggregated together. Afterward, the result is pushed again on the stack.

### Grammar is now ready

Now we will process the grammar. **JinyParser** will apply a semantic analysis, check and transform the grammar to an executable one.

``` java
// process
GrammarElement.ProcessedGrammar grammar = expr.process();

// and print
System.out.println("Grammar tree:");
System.out.println(grammar.toBnf());
```

To execute a source code, follow the [Wiki - Visitor](https://github.com/YannCaron/JinyParser/wiki/Visitor) page.