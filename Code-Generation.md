[ASM](http://asm.ow2.org/) is used for generating byte code.


In generatl, the CodeGenVisitor does the following:  

1. Generates a classfile that implements the Codelet interface. The Codelet interface contains one
parameterless void method, execute.  

2. The visitProgram method should set up the class and create the init method. It should set up
the execute method and then visit its children to add variables and generate code.  

3. When an expression is visited, it should generate code to leave the value of the expression on
top of the stack.  

4. When a declaration is visited, it should add the variable as a field to the classfile. (Later we will
add some local variables, but we won’t do that in this assignment)  

5. See comments in the [TestCodeGeneration](https://github.com/RayZ-O/small-compiler/blob/master/test/java/cop5555sp15/TestCodeGeneration.java) class for more info.