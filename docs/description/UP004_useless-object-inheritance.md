# useless-object-inheritance (UP004)
Added in v0.0.155 ·
Category: complexity ·
Related issues ·
View source
Derived from the pyupgrade linter.
Fix is always available.
## What it does
Checks for classes that inherit from object.
## Why is this bad?
Since Python 3, all classes inherit from object by default, so object can
be omitted from the list of base classes.
## Example
```
class Foo(object): ...
```
## Use instead:
```
class Foo: ...
Fix safety
This fix is unsafe if it would cause comments to be deleted.
```