# any-type (ANN401)
Added in v0.0.108 ·
Category: pedantic ·
Related issues ·
View source
Derived from the flake8-annotations linter.
## What it does
Checks that function arguments and return values are annotated with a more
specific type than Any.
## Why is this bad?
Any is a special type indicating an unconstrained type. When an
expression is annotated with type Any, type checkers will allow all
operations on it.
It's better to be explicit about the type of an expression, and to use
Any as an "escape hatch" only when it is really needed.
## Example
```
from typing import Any
def foo(x: Any) -> Any: ...
```
## Use instead:
```
def foo(x: int) -> int: ...
Known problems
Type aliases are unsupported and can lead to false positives.
For example, the following will trigger this rule inadvertently:
from typing import Any
MyAny = Any
def foo(x: MyAny): ...
```