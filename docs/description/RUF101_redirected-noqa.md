# redirected-noqa (RUF101)
Added in 0.6.0 ·
Category: suspicious ·
Related issues ·
View source
Fix is always available.
## What it does
Checks for noqa directives that use redirected rule codes.
In preview mode, also checks for redirected rule codes and names in
ruff: ignore, ruff: file-ignore, ruff: disable, and ruff: enable comments.
## Why is this bad?
When one of Ruff's rule codes or names has been redirected, the implication is that the rule has
been deprecated in favor of another rule, code, or name. To keep your codebase
consistent and up-to-date, prefer the canonical rule code or name over the deprecated one.
Fix safety
The fix is marked unsafe for range suppressions because replacing a redirected
code or name can change which ruff: enable directive matches a ruff: disable directive.
## Example
```
x = eval(command)  # noqa: PGH001
```
## Use instead:
```
x = eval(command)  # noqa: S307
```