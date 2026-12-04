# os-path-exists (PTH110)
Added in v0.0.231 ·
Category: pedantic ·
Related issues ·
View source
Derived from the flake8-use-pathlib linter.
Fix is sometimes available.
## What it does
Checks for uses of os.path.exists.
## Why is this bad?
pathlib offers a high-level API for path manipulation, as compared to
the lower-level API offered by os.path. When possible, using Path object
methods such as Path.exists() can improve readability over the os.path
module's counterparts (e.g., os.path.exists()).
## Examples
```
import os
os.path.exists("file.py")
```
## Use instead:
```
from pathlib import Path
Path("file.py").exists()
Known issues
While using pathlib can improve the readability and type safety of your code,
it can be less performant than the lower-level alternatives that work directly with strings,
especially on older versions of Python.
Fix Safety
This rule's fix is marked as unsafe if the replacement would remove comments attached to the original expression.
```