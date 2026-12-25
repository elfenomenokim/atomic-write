# atomic-write reference

[README](https://github.com/elfenomenokim/atomic-write/blob/main/README.md) · [한국어](https://github.com/elfenomenokim/atomic-write/blob/main/docs/ko/reference.md)

`from atomic_write import write_text, write_bytes, write_json, atomic_path`. The PyPI name is `feno-atomic-write`.

## `write_text(path, text, *, encoding="utf-8", errors=None, newline=None, mode=None, overwrite=True, durability="file+directory", dir_fd=None, follow_symlinks=True) -> int`

Writes `text` and returns the number of characters written.

## `write_bytes(path, data, *, mode=None, overwrite=True, durability="file+directory", dir_fd=None, follow_symlinks=True) -> int`

Accepts `bytes`, `bytearray` or `memoryview` and returns the number of bytes
written.

## `write_json(path, value, **kwargs) -> int`

Serializes with `json.dumps` before touching the filesystem, so a value that
cannot be encoded leaves the destination untouched. Accepts `indent` (default 2),
`sort_keys` (default `False`), `ensure_ascii` (default `False`), `allow_nan`
(default `True`), `separators` (default the stdlib default), `default` (as in
`json.dumps`) and `newline` (default `"\n"`; `None` for none). Remaining keywords
go to `write_text`.

## `atomic_path(path, **kwargs)`

Context manager yielding a `Staged` file, published when the block exits
normally and discarded when it raises:

```python
from atomic_write import atomic_path

with atomic_path("report.md") as staged:
    for row in rows:
        staged.write(row + "\n")
# report.md is replaced here, only if the loop finished.
```

`binary=True` gives a bytes stream for chunked copies, zip files or uploads.
`staged.path` names the temporary file and `staged.sync()` flushes and fsyncs it,
so a caller can check the staged bytes, or that the destination is unchanged,
before publishing. Calling `staged.discard()` inside the block skips the publish
and keeps the previous file:

```python
import shutil, zipfile

with open(source, "rb") as src, atomic_path(target, binary=True, mode=0o600) as staged:
    shutil.copyfileobj(src, staged)
    staged.sync()
    if not zipfile.is_zipfile(staged.path):
        staged.discard()  # target keeps its previous bytes
```

## Contracts

| Argument | Values | Meaning |
|---|---|---|
| `overwrite` | `True` (default) | Replace an existing file |
| | `False` | Publish a new file; `FileExistsError` if it exists. Uses `os.link`, so of two racing creators exactly one wins |
| `durability` | `none` | No fsync. A crash may lose the new file |
| | `file` | fsync the new bytes before the rename |
| | `file+directory` (default) | Also fsync the directory, so the rename survives a crash |
| | `full` | `file+directory`, plus macOS `F_FULLFSYNC` so the bytes reach stable media, not only the drive cache |
| `mode` | `int` or `None` | `None` keeps the existing file's permissions; a new file gets `0o666` minus the umask |
| | `"umask"` | Every write gets `0o666` minus the umask, ignoring the existing mode, like a plain `open(path, "w")` |
| `dir_fd` | `int` or `None` | Write relative to an open directory descriptor, using that same descriptor for the rename |
| `follow_symlinks` | `True` (default) | Replace the link's target and keep the link |
| | `False` | Replace the link itself |

A failed write never publishes partial bytes: the destination keeps its previous
contents and the temporary file is removed. Serialization happens before the file
is touched.

Two writers of the same path never share a temporary name, so a nested or
concurrent write cannot publish a file another writer is still filling. The
temporary file is always created beside the destination, whatever the process's
working directory (a launchd job runs with `/`).

A directory that cannot be fsynced (`EINVAL` or `ENOTSUP` on SMB or FUSE) is
skipped rather than raised, because the rename has already happened by then.

## Platform notes

- The test suite passes on macOS arm64 (CPython 3.12), Ubuntu 24.04 arm64
  (CPython 3.12) and Windows 11 (CPython 3.10).
- On Windows there are no POSIX permission bits, `dir_fd` is unavailable and a
  directory cannot be fsynced: `mode` only toggles the read-only bit, the
  directory sync is skipped, and the tests for those features are skipped there.
- Windows refuses to replace a file another process holds open. The rename is
  retried for up to about one second before the `PermissionError` surfaces.
- `write_text` uses Python's text mode, so on Windows `newline=None` writes
  `\r\n`, like `open()`. Pass `newline="\n"` for identical bytes on every platform.
- `dir_fd` is a containment tool, not a sandbox: a name containing `..` is still
  resolved by the kernel. Validate names before passing them.

## Limits

- It writes single files. It does not publish a directory tree, a manifest plus
  its members, or a multi-file transaction.
- It does not lock. Callers that need a read-modify-write cycle own their own lock.
- It does not create parent directories and does not expand `~`, as `open()` does not.
  `FileNotFoundError` is raised.
- It does not verify the bytes it wrote by reading them back; `atomic_path` with
  `staged.sync()` lets the caller do that before publishing.
- Publishing puts a new file at the path. A hard link to the old file keeps the old
  content. Extended attributes and ACLs are not copied, and the new file belongs to
  the user who wrote it.
- A process that is killed, or a power cut, in the middle of a write can leave the
  temporary file `.<name>.<32 hex digits>.tmp` in the same folder. The destination
  is not affected, and the leftover can be deleted when no writer is running.
- `overwrite=False` publishes through a hard link. On a filesystem without them,
  such as exFAT, it raises `OSError` (`Operation not supported`) and writes nothing.

## Other tools

- `os.replace` (standard library) does the one-step rename. The temporary file,
  flush, fsync, permissions and cleanup stay yours. Enough when you already have them.
- [safer](https://github.com/rec/safer) wraps `open()`, sockets and callables so
  that a failed block writes nothing. It needs Python 3.10 or later. Fits better
  when you want an `open()`-like object for more than files.
- [python-atomicwrites](https://github.com/untitaker/python-atomicwrites) offers
  atomic replace and `overwrite=False`. Its repository was archived in July 2022.
