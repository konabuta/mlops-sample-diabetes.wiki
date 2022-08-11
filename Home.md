# Coding Guidelines

## Python and Docstrings Style
We use black as a code formatter and flake8 for style checking, and pre-commit for the automatic format toolchain. You could run pre-commit install to install pre-commit so that pre-commit will run on every commit. You could also manually run pre-commit by executing:

```
pre-commit run --all-files
```

In general, we involve autoflake, add-trailing-comma, black, isort, and flake8 in the pre-commit. To find the detailed configuration of each tool:

- black and isort: .github/linters/pyproject.toml
- flake8: .github/linters/tox.ini

We have an identical workflow to check codes on Github. Any pull request without passing all checks will be denied.


## The Zen of Python
We should follow [PEP 20 - The Zen of Python](https://peps.python.org/pep-0020/) when writing python codes.

```
Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```