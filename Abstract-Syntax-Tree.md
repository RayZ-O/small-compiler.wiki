|Phrase Structure|Abstract Class|Concrete classes|
|----------------|:------------:|:--------------:|
|  |[ASTNode](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ASTNode.java)| |
|\<Program\> ::= \<ImportList\> **class** **IDENT** \<Block\>||[Program](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Program.java)|
|\<ImportList\> ∷=( **import IDENT** ( **. IDENT** )* **;**) *||List\<[QualifiedName](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/QualifiedName.java)\>|
||[BlockElem](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/BlockElem.java)||
|\<Block\> ∷= **{** (\<Declaration\> **;** \| \<Statement\> **;** )* **}**||[Block](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Block.java)|
||[Declaration](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Declaration.java)||
|\<Declaration\> :≔ **def** \<VarDec\>||VarDec extends Declaration| 
|\<Declaration\> :≔ **def** \<ClosureDec\>||ClosureDec extends Declaration|
|\<VarDec\> ∷= **IDENT** ( **:** \<Type\> \| ϵ ) **;**||[VarDec](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/VarDec.java)|
|\<ClosureDec\> ∷= **IDENT =** \<Closure\>||[ClosureDec](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ClosureDec.java)|
|\<Closure\> ∷= **{** \<FormalArgList\> **->** \<StatementList\> **}**||[Closure](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Closure.java)|
|\<FormalArgList\> ∷= ϵ \| \<VarDec\> (**,** \<VarDec\>)* ||List\<VarDec\>|
||[Type](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Type.java)||
|\<Type\> ::= \<SimpleType\> ||SimpleType extends Type|
|\<Type\> ::= \<KeyValueType\> ||KeyValueType extends Type|
|\<Type\> ::= \<ListType\>  ||ListType extends Type|
|\<SimpleType\> ::= **int \| boolean \| string**  ||[SimpleType](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/SimpleType.java)|
|\<KeyValueType\> ::= **@@ [** <SimpleType> **:** \<Type\>**]**  ||[KeyValueType](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/KeyValueType.java)|
|\<ListType\> ∷= **@ [** \<Type\> **]**  ||[ListType](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ListType.java)|
|\<Statement\> ::= \<LValue\> **=** \<Expression\>||[AssignmentStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/AssignmentStatement.java)|
|\<Statement\> ::=  **print** \<Expression\>||[PrintStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/PrintStatement.java)|
|\<Statement\> ::=  **while (**\<Expression\>**)** \<Block\>||[WhileStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/WhileStatement.java)|
|\<Statement\> ::=  **while* (** \<Expression\>**)** \<Block\>||[WhileStarStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/WhileStarStatement.java)|
|\<Statement\> ::=  **while* (**\<RangeExpression\>**)** \<Block\>||[WhileRangeStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/WhileRangeStatement.java)|
|\<Statement\> ::=  **if (**\<Expression\>**)** \<Block\>||[IfStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/IfStatement.java)|
|\<Statement\> ::=  **if (**\<Expression\>**)** \<Block\> **else** \<Block\>||[IfElseStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/IfElseStatement.java)|
|\<Statement\> ::=  **%**\<Expression\>||[ExpressionStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ExpressionStatement.java)|
|\<Statement\> ::=  **return** \<Expression\>||[ReturnStatement](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ReturnStatement.java)|
|\<Statement\> ::=  ϵ||Should not add anything to the AST|

