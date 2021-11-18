# Chapter 1

## Java Development Kit

To create and run Java programs a *Java Development Kit* (JDK) is needed. This kit contains the minimum software to do Java development. It is possible to download a JDK for every OS at [Oracle JDK](https://www.oracle.com/java/technologies/downloads/). Oracle, which is Java owner and maintainer, releases different and updated versions of a JDK through years, for this certification the version required is 11 (released in 2018). Once a JDK is downloaded it is possible to look at its content and see some programs:

 - **javac**: this is the java compiler and its goal is to compile *.java* files into their binary representation, a *.class* file. Likewise other compiled languages (C++ for example) Java programs are not compiled into machine code. This is because Java code is run into a virtual machine and the bytecode produced by a compiler is called *Java bytecode*. (More on javac at [Oracle javac documentation](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/javac.html)). From Java 11 it is possible to run a program without issuing the *javac* command first. This feature is called launching [single-file source code](https://openjdk.java.net/jeps/330) programs.

- **java**: this program is responsible to execute a compiled Java program. It launches a *Java Virtual Machine* (JVM), loads the code and calls the main method. ([java Documentation](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/java.html), [How code is loaded, linked and initialized](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-5.html)).

- **jar**: to create jar files. [jar documentation](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/jar.html).

- **javadoc**: command for generating documentation. ([The javadoc tool](https://www.oracle.com/it/technical-resources/articles/java/javadoc-tool.html)).


## Classes

Usually a Java class is defined in its own java file and it is declared as public. Java, anyway, does not require a class to be public (it can be public or package). It is possible also to define more classes inside a java file, the only constraint is that if a java file contains a public class its name must be the same of the file and it can be the only public class declared into that file. Almost all modifiers are allowed in a class definition, the only two exceptions are: **static** and **private**. [Code examples to check the rules mentioned above](https://github.com/GJGits/1zo-819/tree/main/chapter1/c11), every file into this folder can be compiled with the command: `javac <filename>`.

## The main method

The entry point for every java application is the **main** method that is invoked by the JVM after the startup process. This method must be unique inside a program (even though the compiler does not make this check) and it signature has some constraint that are meant to be followed otherwise the JVM cannot start the program. 

## Packages

## JARs