## Objects

To create an instance of a class it is mandatory to use the `new` keyword using the following syntax:

```
Aclass ref = new Aclass(<constructor arguments here...>);
```

this statement invokes one constructor of `AClass` (the one that matches the signature of provided arguments), allocates memory in the heap for the new object and return a reference (a pointer) to that object that will be stored into the `ref` variable. A class can provide several constructors, each one with a different signature, anyway the compiler is capable to provide the default construct (a do nothing constructor) if the class does not provide one. Every class can declare fields, these can be references to objects or they can be primitive variables. References as said before hold a pointer for an object, a primitive type (basically numbers and char types) hold directly a value. A field can be either an **instance variable** if it belongs to an instance of an object or it can be a **class variable** (a.k.a. *static* variables) if it belongs to the class. ([Code snippets](https://github.com/GJGits/1zo-819/tree/main/chapter2/c21))

## Declare and initialize variables

A *variable* is a human readable name for a piece of memory that stores data, i.e from the compiler point of view a variable is just a place holder for an address. Java, as other programming languages has strict rules about what kind of names are possible to give to variables

 - a variable name must begin with a letter, a $ symbol or a _ symbol
 - a variable name can include numbers, but it can not start with a number
 - since java 9 a single underscore is not allowed as a variable name
 - it is not possible to use a [java reserved word](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/_keywords.html)

Name to variables are usually given in any of the following styles

 - snake_case: in this case a variable that is meant to store a first name would be named something like `first_name`
 - CamelCase: in this case instead a first name variable would be named `firstName`

in java programs the most used style is the `CamelCase`, anyway the important rules are consistency (use the same style in all the code) and avoid giving names that start with an upper case letter that can be confused with a class name. In java it is possible to **declare and initialize multiple variables in a statement**. Variables in this case must be of the same type and the type must be provided once and at the beginning of the statement. In this kind of statements it also possible to initialize none, one, all or only a subset of the variables. Before it can be used a variable must be initialized, some variables have a default value, others need the programmer to specify it.

 - instance and class variables have a default value that is 0 for numbers, false for booleans, null for objects and '\u0000' (NUL) for chars
 - local variables have not a default value

Trying to use a variable before it is initialized leads to a compiler error, the compiler is indeed capable of spot a not initialized variable even in complex situations such as the ones where there are control statements. ([Code snippets](https://github.com/GJGits/1zo-819/tree/main/chapter2/c22))

## The use of var

The keyword var is introduced in java 11 and it used to define a placeholder for a variable type. The word `var` can replace the type of a variable whatever it is a primitive or a not primitive one. There are however some rules to remember

 - var can be used only as a local variable
 - a var variable must be initialized on the same statement where it is declared. It is in this statement that the compiler infer the actual type
 - the value of var can change, its type not
 - a var cannot be initialized with null, unless using an explicit cast that help the compiler know which kind of variable we are declaring, for example `var a = (Person)null` is allowed.
 - a var is not allowed in a multiple variables declaration

## Destroying Objects

In java there is a process that frees memory and it is called garbage collector. As a developer the important thing is to understand the life cycle of an object and to know when a piece of memory belonging to an object can be reclaimed. It doesn't mean that when an object is eligible for a garbage collection that it will immediately destroyed, but it is important to understand when an object can be eligible for a garbage collection in order to help the garbage collector and avoid out of memory situations. The JVM monitors objects inside a program and they will remain in the heap as long they are reachable. An object is reachable if either of the following situations occurs

 - the object has no more references pointing to it
 - all references to the object have gone out of scope

Java has a built-in method to support the garbage collection, the `System.gc()` method. This method however is not guaranteed to take any action and it is not even guaranteed to be executed. 