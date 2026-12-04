# django-raw-sql (S611)
Added in v0.2.0 ·
Category: security ·
Related issues ·
View source
Derived from the flake8-bandit linter.
## What it does
Checks for uses of Django's RawSQL function.
## Why is this bad?
Django's RawSQL function can be used to execute arbitrary SQL queries,
which can in turn lead to SQL injection vulnerabilities.
## Example
```
from django.db.models.expressions import RawSQL
from django.contrib.auth.models import User
User.objects.annotate(val=RawSQL("%s" % input_param, []))
```