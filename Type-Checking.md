The [SymbolTable class](https://github.com/RayZ-O/small-compiler/blob/master/src/main/java/cop5555sp15/symbolTable/SymbolTable.java) implements a LeBlanc-Cook symbol table.

In general the TypeCheckVisitor does the following:  
 
1. Enters and leaves scopes (calling appropriate SymbolTable methods at the beginning and end of
blocks)  

2. For each declaration, add the (name, Declaration) mapping to the symbol table, ensuring that
the name has not already been defined in the current scope.  

3. For each expression, infer its type and store in the (new) expressionType variable. If the
expression has multiple operands, ensure that the types are correct. It is convenient to return
the type of an expression from the expressions visit method.  

4. When a variable is used (as in IdentExpression) its type is obtained by looking it up in the
SymbolTable. If it isn’t defined in the current scope, this is a type checking error.  

5. Ensure that any expressions appearing in statements have an appropriate type for the constext.  

6. Use JVM types to describe types. This will be convenient during code generation.  

7. When a type checking error occurs, the throw a new TypeCheckException with a useful error
message  