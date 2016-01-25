|Phrase Structure|Abstract Class|Concrete classes|
|----------------|:------------:|:--------------:|
|  |[ASTNode](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ASTNode.java)| |
|\<Program\> ::= \<ImportList\> **class** **IDENT** \<Block\>||[Program](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Program.java)|
|\<ImportList\> ∷=( **import IDENT** ( **. IDENT** )* **;**) *||List\<[QualifiedName](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/QualifiedName.java)\>|
||[BlockElem](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/BlockElem.java)||
|\<Block\> ∷= **{** (\<Declaration\> **;** \| \<Statement\> **;** )* **}**||[Block](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Block.java)|
||[Declaration](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/Declaration.java)||
|\<Declaration\> :≔ **def** \<VarDec\>||[VarDec](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/VarDec.java)| 
|\<Declaration\> :≔ **def** \<ClosureDec\>||[ClosureDec](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/ast/ClosureDec.java)|
