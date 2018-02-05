# Welcome to the YASPL.2 wiki!

Yaspl.2 is a toy language developed for my Compiler Course at University of Salerno (Italy). This is the front-end of the compiler composed by the following components:

1. Lexical Analyzer.
2. Syntax Analyzer.
3. Semantic Analyzer.
4. C Code generator.

The back end is performed using **_clang_** generating LLVM. 

# Build from source

## Requirements
1. Git installed
2. Maven 3 installed
3. The Java JDK or the Open JDK environment.
4. (optional) if you want compile in javascript install **Emscripten SDK**

## Installation 
1. Clone the repository with the command: `git clone "repository url"`
2. Build using maven `mvn clean compile assembly:single`
3. Copy the jar in a preferred directory.

## Run file
1. Exec `java -jar yaspl2cc -jar filename`
2. If you want an xml version of your source add `-xml` option
3. If you want a js version of your source add `-web` option
