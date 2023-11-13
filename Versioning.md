# Versioning

Lute follows the version notes in https://packaging.python.org/en/latest/specifications/version-specifiers/#version-specifiers

The current Lute version is specified in `lute/__init__.py`, and is pulled into the `pyproject.toml` using flit`s `dynamic` keyword.  Lute uses something like, `<major>`.`<minor>`.`<patch>`.

* `<major>` will likely stay at 3, as different modes (e.g. a thick client) will only be extensions of the current code.
* `<minor>` will increment on breaking DB schema changes, in case anyone writes scripts that directly hit the DB, or breaking API changes if and when an API is released.