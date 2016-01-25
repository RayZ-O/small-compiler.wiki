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
||[Expression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Expression.java)||
|\<ClosureEvalExpression\> ∷= **IDENT (**\<ExpressionList\>**)** ||[ClosureEvalExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ClosureEvalExpression.java)|
||[LValue](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/LValue.java)||
|\<LValue\> ::= **IDENT**||[IdentLValue](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/IdentLValue.java)|
|\<LValue\> ::= **IDENT [** \<Expression\> **]**||[ExpressionLValue](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ExpressionLValue.java)|
|\<List\> ∷= **@ [** <ExpressionList> **]**||[ListExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ListExpression.java)|
|\<ExpressionList\> ∷= ϵ \| \<Expression\> ( **,** \<Expression\> )*||List\<Expression\>|
|\<KeyValueExpression\> ::= \<Expression\> **:** \<Expression\>||[KeyValueExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/KeyValueExpression.java)| 
|\<KeyValueList\> ∷= ϵ \| \<KeyValueExpression\> ( **,** \<KeyValueExpression\> ) *||List\<KeyValueExpression\>|  
|\<MapList\> ∷= **@@[** \<KeyValueList\> **]**||[MapListExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/MapListExpression.java)|
|\<RangeExpr\> ∷ \<Expression\> **..** \<Expression\> ||[RangeExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/RangeExpression.java)| 
|\<Expression\> ::= \<Term\> (\<RelOp\> \<Term\>)*||[BinaryExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/BinaryExpression.java)| 
|\<Term\> ::= \<Elem\> (\<WeakOp\> \<Elem\>)*||[BinaryExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/BinaryExpression.java)|
|\<Elem\> ::= \<Thing\> ( \<StrongOp\> \<Thing\>)*||[BinaryExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/BinaryExpression.java)|
|\<Thing\> ∷= \<Factor\> ( \<VeryStrongOp\> \<Factor\> )*||[BinaryExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/BinaryExpression.java)|
|\<Factor\>::= **IDENT**||[IdentExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/IdentExpression.java)| 
|\<Factor\>::= **IDENT [** \<Expression\> **]** ||[ListOrMapElemExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ListOrMapElemExpression.java)|
|\<Factor\>::= **INT_LIT**||[IntLitExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/IntLitExpression.java)|
|\<Factor\>::= **true** \| **false**||[BooleanLitExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/BooleanLitExpression.java)|
|\<Factor\>::= **STRING_LIT**||[StringLitExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/StringLitExpression.java)|
|\<Factor\>::= **(** \<Expression\> **)**||result of \<Expression\>| 
|\<Factor\>::= **!** \<Factor\>||[UnaryExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/UnaryExpression.java)| 
|\<Factor\>::= **-**\<Factor\> ||[UnaryExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/UnaryExpression.java)|
|\<Factor\>::= **size(**\<Expression\> **)** ||[SizeExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/SizeExpression.java)|
|\<Factor\>::= **key(**\<Expression **)** ||[KeyExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/KeyExpression.java)|
|\<Factor\>::= **value(**\<Expression \>**)** ||[ValueExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ValueExpression.java)|
|\<Factor\>::= \<ClosureEvalExpression\> ||[ClosureEvalExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ClosureEvalExpression.java)|
|\<Factor\>::= \<Closure\> ||[ClosureExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ClosureExpression.java)|
|\<Factor\>::= \<List\>||[ListExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ListExpression.java)|
|\<Factor\>::= \<MapList\> ||[MapListExpression](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/MapListExpression.java)|

