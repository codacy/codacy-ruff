# unused-lambda-argument (ARG005)
Added in v0.0.168 ·
Category: pedantic ·
Related issues ·
View source
Derived from the flake8-unused-arguments linter.
## What it does
Checks for the presence of unused arguments in lambda expression
definitions.
## Why is this bad?
An argument that is defined but not used is likely a mistake, and should
be removed to avoid confusion.
If a variable is intentionally defined-but-not-used, it should be
prefixed with an underscore, or some other value that adheres to the
lint.dummy-variable-rgx pattern.
## Example
```
my_list = [1, 2, 3, 4, 5]
squares = map(lambda x, y: x**2, my_list)
```
## Use instead:
```
my_list = [1, 2, 3, 4, 5]
squares = map(lambda x: x**2, my_list)
```