# os-symlink (PTH211)
Added in 0.13.0 ·
Category: pedantic ·
Related issues ·
View source
Derived from the flake8-use-pathlib linter.
Fix is sometimes available.
## What it does
Checks for uses of os.symlink.
## Why is this bad?
pathlib offers a high-level API for path manipulation, as compared to
the lower-level API offered by os.symlink.
## Example
```
import os
os.symlink("usr/bin/python", "tmp/python", target_is_directory=False)
```
## Use instead:
```
from pathlib import Path
Path("tmp/python").symlink_to("usr/bin/python")
Known issues
While using pathlib can improve the readability and type safety of your code,
it can be less performant than the lower-level alternatives that work directly with strings,
especially on older versions of Python.
Fix Safety
This rule's fix is marked as unsafe if the replacement would remove comments attached to the original expression.
```