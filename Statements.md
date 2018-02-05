The sequence of the instruction in a YASPL program is controlled by **Statements**. More statements are grouped in a **CompositeStatement**. The possible statements are the following:

1. Read Statement
2. Write Statement
3. Assign Statement
4. If Statement
5. If Else Statement
6. While Statement

### Read Statement
Is composed by one or more identifiers followed by a list of types. The identifier types and the list of types must be equals. The value passed on standard input must be separated by a white space. Example:

`first, second <- int, int; //this code work if either first and second are integers`

### Write statement
Is composed by one or more expressions. The result of the expressions are concatenated an a unique string. Example:

`"Result is", first+second ->;`

### Assign Statement
An assign statement is composed by an identifier followed by an expression. Is possible to assign integer or double to an identifier. Example:

`intValue = 12;`

### If Statement
Is composed by a condition and a list of statement that are called when the condition is true. The condition must be a boolean expression (must return true or false). Example:

```
if(a > b) then {
  ifbody...
};
```

### If Else Statement
A more complex control structure composed by a condition, a list of statements when the condition is true, and a list of statements when the condition is false. Example:

```
if(a > b) then {
  ifbody...
}else{
  elsebody...
};
```

**Note:** Is possible to nested IfStatement and IfElseStatement to compose a more complex control structure. For example:

```
if(firstCondition) then{ 
  if(firstNestedCondition) then{
     firstNestedIfStatements
  }else{
     firstNestedElseStatements
  };
};
```

### While Statement
Is composed by an condition and a list of statements. The condition must be a boolean expression. This statement exec all the statements's list of his body until the condition is true

```
while(whileCondition) do {
  whileStatementsList
};
```




