# GPL (codename) specifications

##### Revision : 07-20-2019


## BNF description of the language's grammar

```
<source-unit> ::= <items>

<items> ::=   <item> | <item> <items>

<item> ::= <module-item> | <use-directive> | <statements>

<module-item> ::= <visibility> 'module' <identifier> '{' <items> '}'

<visibility> ::= 'public' | ''

<use-directive> ::= 'use' <module-path>

<module-path> ::= <identifier> '::' <module-path> | <identifier>

<statements> ::= <statement> | <statement> <statements>

<statement> ::= <declaration>  | <definition> | <if-statement> | <loop-statement> | <while-statement> | <assignment>

<declaration> ::= <identifiers> ':'' <attributes> <type> ';' | <enum-declaration>

<definition> ::= <identifiers> ':' <attributes> <type> '=' <expression> ';' | <identifiers> ':=' <expression> ';'

<identifiers> ::= <identifier> ',' <identifiers> | <identifier>

<attributes> ::= ''

<type> ::= <builtin-types> | <function-declaration>

<builtin-types> ::= 'int8' | 'int16' | 'int32' | 'int64' | 'uint8' | 'uint16' | 'uint32' | 'uint64' | 'float' | 'double' | 'bool' | 'char' | 'string'

<assignment> ::= <unary-expression> '=' <expression> ';'

<if-statement> ::= 'if' <expression> <block> | 'if' <expression> <block> 'else' <block>

<loop-statement> ::= 'loop' <block>

<while-statement> ::= 'while' <expression> <block>

<block> ::= '{' <statements> '}'

<expression> ::= <unary-expression> | <binary-expression> | <function-def> | <literal>

<function-decl> ::= '(' <function-args> ')' '->' <type> | '(' <function-args> ')';

<function-args> ::= <single-func-arg> ',' <function-args> | <single-func-arg>;

<single-func-arg> ::= <declaration> | <type>

<function-def> ::= <function-capture> <function-decl> <block>

<function-capture> ::= '[' <capture-list> ']'

<capture-list> ::= <unary-expression> ',' <capture-list> | <unary-expression>

<unary-expression> ::= <primary> | '!' <primary> | '-' <primary> | <primary> '.' <unary-expression>

<primary> ::= <identifier> | <literal>

<binary-expression> ::= <comparison-expr> '!=' <comparison-expr> | <comparison-expr> '==' <comparison-expr>

<comparison-expr> ::= <low-precedence-expr> '>' <low-precedence-expr> | 
                      <low-precedence-expr> '>=' <low-precedence-expr> | 
                      <low-precedence-expr> '<' <low-precedence-expr> |
                      <low-precedence-expr> '<=' <low-precedence-expr>

<low-precedence-expr> ::= <high-precedence-expr> '+' <high-precedence-expr> | 
                          <high-precedence-expr> '-' <high-precedence-expr>

<high-precedence-expr> ::= <unary-expression> '\*' <unary-expression> | <unary-expression> '/' <unary-expression>

<enum-declaration> ::= 'enum' <identifier> '{' <enum-values-list> '}'

<enum-values-list> ::= <enum-value> ',' <enum-values-list> | <enum-value>

<enum-value> ::= <identifier> | <identifier> '=' <expression>
```