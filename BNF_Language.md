```
<source-unit> ::= <items>

<items> ::=   <item> 
            | <item> <items>

<item> ::= <module-item> | <use-directive> | <statements>

<module-item> ::= <visibility> 'module' <identifier> '{' <items> '}'

<visibility> ::= 'public' | ''

<use-directive> ::= 'use' <module-path>

<module-path> ::= <identifier> '::' <module-path> | <identifier>

<statements> ::= <statement> | <statement> <statements>

<statement> ::= <declaration> | <definition> | <if-statement> | <loop-statement> | <while-statement>

<declaration> ::= <identifiers> : <attributes> <type>

<definition> ::= <identifiers> ':' <attributes> <type> '=' <value> | <identifiers> ':=' <value>

<identifiers> ::= <identifier> ',' <identifiers> | <identifier>

<attributes> ::= ''

<type> ::= <builtin-types>

<builtin-types> ::= 'int8' | 'int16' | 'int32' | 'int64' | 'uint8' | 'uint16' | 'uint32' | 'uint64' | float | double | bool | char | string

<value> ::= <expression> | <function-def>
```