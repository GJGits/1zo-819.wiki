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

The entry point for every java application is the **main** method that is invoked by the JVM after the startup process. This method must be unique inside a program (even though the compiler does not make this check) and it signature has some constraint that are meant to be followed otherwise the JVM cannot start the program. It is possible to find code snippets for main [here](https://github.com/GJGits/1zo-819/tree/main/chapter1/c12). To compile and run these examples the possible approaches are:

1)

```
 javac <filename>
 java <classname>
```

2)

```
java <classname>
```

This second approach is possible because of the [single-file source code](https://openjdk.java.net/jeps/330) feature. As for every language main method it is possible to pass arguments to the program via command line. As the main method signature suggests these arguments are treated as String no matter the intrinsic value of the parameter, for example a value equals to one will be converted in a string containing the "1" character. Parameters in the command line are space separated, for this reason it is necessary to wrap single values containing space into double quotes. For instance to pass the value Jhon Doe as a single value we should issue the command: `java <classname> "Jhon Doe"`. In java unlike other languages the first parameter (args[0]) is the first element given by the command line and not the program name.

## Packages

Java classes are grouped into packages and the import statement tells the compiler which package to look in to find a class. Package names are hierarchical and they have some conventions. Package names that begin with *java* or *javax* come with the JDK if a package instead starts in another way it should be a third-party library and its name should be in a url reverse order, so a package name like com.google.whatever tell us that it comes from google.com. Hierarchy in packages is expressed through the "." character, in the previous example google is a *child package* of com and whatever is a child package of google. In a filesystem this hierarchy is expressed as a directory hierarchy, the previous example will produce something like this:

```
 - com
 |-- google
   |-- whatever

```

Naming a package alphanumeric and -_ characters are allowed and the "." character must be used to represent the hierarchy. Classes in the same package can be imported together with a single import statement using the wildcard * . This is a shortcut to include all classes inside a package. There are two important aspects to know of this shortcut:

 - it makes all classes inside available to the caller but the same it does not apply to the sub-packages. Let's say that there is a package `a.b.c`, using `import a.*` will make all classes inside b available but not the ones inside c.
- it does not load all classes inside that package, the compiling figures out what is needed so this call does not slow down program execution.

Using imports in a java program can lead in three cases of **redundancy**:

 - `import java.lang.*;`: java.lang is a special package that is imported by default, this is the reason why it is possible to use `System` without to need to importing it
 - `import java.lang.*; import java.lang.System`: as said before System is included into java.lang so importing it a second time is redundant.
 - import a class in the same package of the class that tries to import it: java always looks into the current package to find the definition of the class.

One source of trouble with packages and imports are **naming conflicts** a situation on which a compiler cannot understand what class is meant to be used. A classic example is the Date class that is present both in java.util and java.sql packages. If these two imports are present and the Date class is used as a field or in a method it can lead to compilation errors. So far the code examples shown has been in the **default package**, this a special and unnamed package that should be used for small tests only. [Code snippets here](https://github.com/GJGits/1zo-819/tree/main/chapter1/c13).

## JARs

From the [Oracle documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/jar/jarGuide.html): "*JAR stands for Java ARchive. It's a file format based on the popular ZIP file format and is used for aggregating many files into one. Although JAR can be used as a general archiving tool, the primary motivation for its development was so that Java applets and their requisite components (.class files, images and sounds) can be downloaded to a browser in a single HTTP transaction, rather than opening a new connection for each piece. JAR consists of a zip archive, as defined by PKWARE, containing a manifest file and potentially signature files, as defined in the [JAR File Specification](https://docs.oracle.com/javase/8/docs/technotes/guides/jar/jar.html).*". The simplest commands to create a JAR starting from files in the current directory are:



```
jar -cvf myJarFile.jar .
jar --create --verbose --file myJarFile.jar .
```

Both of the previous commands produce the same result, they differ just for a matter of syntax. It is possible also to provide a directory instead of using the current one:

```
jar -cvf myJarFile.jar -C <list of space separated input here>
```

Here [code snippets](https://github.com/GJGits/1zo-819/tree/main/chapter1/c14).