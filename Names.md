Names are used to refer to entities into the program

## Declaration
A declaration can be of two types:

1. Variable Declaration
2. Function Declaration

### Variable Declaration
A variable declaration is in the following form:

`type identifierList;`

Where identifierList is a set of identifiers. For example if we want to declare two int variables we do the following.

`int first, second;`

### Function declaration
A function declaration is in the following form:

```
def functionName(variabledeclarationsList;) :parameterdelcarations;{
  body function
};
```

where variabledeclarationList is a set of variable declaration and parameter declaration is a set of another variable declaration. This type of form is useful to create function that return multiple parameter. A function must have at least one output parameter but can have zero argument. Example:

```
def sum(int first, second;) :int result;{
  result = first + second;
}
```

### Scope Region
There are 2 main scope region.
1. Global scope. Visible by function and main
2. Function Scope. All the variables are visible within function and there are the possibility to generate shadowing.

### Shadowing
All input parameter and output parameter in a specific function must be different. But an input/ouyput parameter can be the same name of a variable declared into the global scope. For example this code snippet is valid:

```
head int value; 
def function(int value) :int result;{
  ...etc
};
```

But this code generate an error:

```
head int value; 
def function(int value, second) :int value;{
  ...etc
};
``` 

### Function Call
A function call is performed passing the name of the function, the input parameters and the output parameters. Input and output parameters are separated by a semicolon. The order of actual parameter must check the order of formal parameter. Example:

```
head
int first,second, result;
def sum(int a,b;) :int result; {
result = a + b;
};
/*In the start block*/
sum(first, second:result);
```
