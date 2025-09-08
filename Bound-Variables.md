A bound variable is nothing more than a Func<object> used to dynamically retrieve a value. These are defined with Lambda Functions:
```cs
var some_variable = 1;
Func<object> bound_variable = () => some_variable;
```
In this example, if the value of some_variable were to change the bound_variable will detect this and dynamically update.


