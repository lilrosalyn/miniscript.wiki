# Functions

A function is a often named block of code that accepts multiple values as parameters.

Functions take a fairly familiar approach in MiniScript as they do in other languages.
They can be declared as below:
```
func <function name>(...<parameter name>: <parameter type>) [-> <return type>]
```

Here is an example of a function:
```
func sum(input: number[]) -> number {
  // ...
}
```

Functions can be referenced and called by their name with a list of appropriate arguments (ex. `sum([1, 2, 3])`)