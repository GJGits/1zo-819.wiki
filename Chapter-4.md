## Switch statement

The syntax of a switch statement in Java is the following:

 ```
 switch(variable) {
   case constantExpression1:
     // code here
     break;
   case constantExpression2:
     // code here
     break;
   default:
     // code here
 }
 ```

The following is a list of supported types for `variable` in the previous example:

 - byte and Byte
 - short and Short
 - int and Integer
 - char and Character
 - String
 - enum values
 - var (if the type is one of the previous one)

For numeric data types the compiler performs automatically a cast if necessary.
`break` are optional, but omitting them change the execution flow of a switch statement. If, for example, the break after `constantExpression1` had been omitted then also the code inside the `constantExpression2` would have been executed. Nor the default and in general a case is required to write a valid switch statement, the following code indeed compiles:

```
switch(variable) {}
```
Case values must be constant at compile time, this means that is possible to use only literals, enum constants or final constant variables.

## For loop

The basic form of a for loop is 

```
for (initialization; booleanExpression; updateStatement) {
  // code here
}
```

The **initialization** block can contain more than one statement separated by a comma, anyway variables initialized here must be of the same type. The **updateStatement** can also contain more than one statement separated by a comma. Initialization and update statements are optional, the same for the boolean expression. If the boolean expression is omitted anyway the for loop would become an infinite for loop. The semicolons instead are not optional, this is what a minimal, infinite for loop looks like

```
for(;;) {
 // code here
}
```

In Java it is possible to further control the execution flow of a loop with `break`, `continue` and a `label`. If a label is not provide a break will interrupt the current loop execution, while the continue keyword makes the code jump to the control statement. Even though this is the default behaviour of these two keywords it is possible to provide a label in order to select where to jump inside a loop or where to exit. The following is an example of how to use a label

```
A_LABEL: for (int i = 0; i < 10; i++) {
  int z = 1;
  for (int j = 0; j < 10; j++) {
    break A_LABEL;
  }
}

```

A label and this kind of Java is not the same of a `go to` statement, in Java it is possible to declare a label only at the header of a loop and it is possible use it only with a break or continue statement and inside a loop.