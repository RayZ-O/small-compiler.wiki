Welcome to the small-compiler wiki!

## Overview
A small programming language compiler is incrementally implemented using [Test-driven development(TDD)](https://en.wikipedia.org/wiki/Test-driven_development) in Java. JUnit is used as the unit test framework.

## Implementation details
* [Lexical structure](https://github.com/RayZ-O/small-compiler/wiki/Lexical-structure)
* [Phrase Structure](https://github.com/RayZ-O/small-compiler/wiki/Phrase-Structure)
* [Abstract Syntax Tree](https://github.com/RayZ-O/small-compiler/wiki/Abstract-Syntax-Tree)  

Use Visitor Pattern, traverse the Abstract Syntax Tree 2 times to do:  
* [Type Checking](https://github.com/RayZ-O/small-compiler/wiki/Type-Checking)
* [Code Generation](https://github.com/RayZ-O/small-compiler/wiki/Code-Generation)

  
  
Required Libraries:
* JUnit 4.11
* ASM 5.0.3
