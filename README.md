<div align="center">

<img src="https://raw.githubusercontent.com/elfenomenokim/atomic-write/main/docs/logo.svg" width="96" height="96" alt="A file icon with a check mark">

# atomic-write

**Rewrite a file without ever leaving it half written.**

[한국어](https://github.com/elfenomenokim/atomic-write/blob/main/README.ko.md) · [Install](#install) · [First use](#first-use) · [Reference](https://github.com/elfenomenokim/atomic-write/blob/main/docs/reference.md)

[![PyPI](https://img.shields.io/pypi/v/feno-atomic-write?label=pypi)](https://pypi.org/project/feno-atomic-write/)
[![tests](https://github.com/elfenomenokim/atomic-write/actions/workflows/tests.yml/badge.svg)](https://github.com/elfenomenokim/atomic-write/actions/workflows/tests.yml)
[![license](https://img.shields.io/github/license/elfenomenokim/atomic-write)](https://github.com/elfenomenokim/atomic-write/blob/main/LICENSE)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/atomic-write/main/docs/diagrams/write-path.dark.png">
    <img src="https://raw.githubusercontent.com/elfenomenokim/atomic-write/main/docs/diagrams/write-path.light.png" width="560" alt="New content is written to a temporary file in the same folder. When all of it is written, your file is replaced in one step. If the write fails, your file stays and the temporary one is removed.">
  </picture>
</p>

A program that dies while saving can leave your settings empty or cut in half. atomic-write is a small Python library that writes the new content beside the file and swaps it in only when it is complete.

Use it to:

- save a settings or state file that must never be left broken
- rewrite a token file and keep its `0600` permissions
- let only one of two processes create a file

## Why use it

- **One call instead of a recipe.** Temporary file, flush to disk, rename and cleanup are done for you.
- **A failed write leaves the old file.** An exception, a full disk or a killed process changes nothing in it.
- **Permissions and links survive.** A `0600` file stays `0600`, and a symlink stays a symlink.
- **The first writer wins.** With `overwrite=False`, an existing file is never replaced.
- **Nothing to pull in.** Pure Python 3.9+, no dependencies. Tested on macOS, Linux and Windows.

Sometimes the standard library or another tool fits better: see the [comparison](https://github.com/elfenomenokim/atomic-write/blob/main/docs/reference.md#other-tools).

## Install

```sh
python3 -m venv .venv
.venv/bin/pip install feno-atomic-write
```

Windows PowerShell: `py -m venv .venv`, then `.venv\Scripts\pip install feno-atomic-write`, and run files with `.venv\Scripts\python`. In a uv project: `uv add feno-atomic-write`. You import it as `atomic_write`.

## First use

**1. Save a file.** Put this in `save.py`. It prints nothing and creates `state.json`:

```python
from atomic_write import write_json

write_json("state.json", {"remaining": 42})
```

```sh
.venv/bin/python save.py
```

**2. Write a script that stops halfway.** Put this in `stop.py`:

```python
from atomic_write import atomic_path

try:
    with atomic_path("state.json") as staged:
        staged.write('{"remaining": ')  # a file object
        raise RuntimeError("stopped in the middle")
except RuntimeError as error:
    print(error)

print(open("state.json").read(), end="")
```

**3. Run it** (Windows: `.venv\Scripts\python stop.py`). The old file is still whole:

```sh
.venv/bin/python stop.py
```

```text
stopped in the middle
{
  "remaining": 42
}
```

The other calls are `write_text` and `write_bytes`. Two you may want:

```python
from atomic_write import write_json, write_text

write_text("token", "abc123", mode=0o600)         # private on macOS and Linux
write_json("owner.json", {"pid": 4242}, overwrite=False)  # fails if owner.json exists
```

## Before you use it

- It does not create folders and does not expand `~`. Use `os.path.expanduser`.
- It does not lock and writes one file at a time. To read, change and write, hold your own lock.
- The result is a new file. Hard links keep the old content, and extended attributes and access lists are not copied.
- A killed process or a power cut can leave a hidden `.name.….tmp` file beside yours.
- `overwrite=False` needs hard links, so it fails on FAT and exFAT drives.
- The default flushes the file and folder. On a Mac, add `durability="full"` to empty the drive cache too.
- On Windows, replacing a file another program holds open raises `PermissionError` after about a second.

Every option and platform difference is in the [reference](https://github.com/elfenomenokim/atomic-write/blob/main/docs/reference.md).

[Changelog](https://github.com/elfenomenokim/atomic-write/blob/main/CHANGELOG.md) · [Contributing](https://github.com/elfenomenokim/atomic-write/blob/main/CONTRIBUTING.md) · [Security](https://github.com/elfenomenokim/atomic-write/blob/main/SECURITY.md) · [Report a problem](https://github.com/elfenomenokim/atomic-write/issues/new/choose)

---

If it saved a file of yours, a [star](https://github.com/elfenomenokim/atomic-write) helps others find it.

[MIT licence](https://github.com/elfenomenokim/atomic-write/blob/main/LICENSE)
