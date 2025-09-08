This is the inverse of a Bound Variable and is simply an `Action<object>`. This is used to dynamically set a value when triggered:
```csharp
Action<object> bound_action = (newValue) => some_variable = newValue;
```
