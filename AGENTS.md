# Agent guide

## Set up for a user

Goal: the user's Python project can `from atomic_write import write_text, write_json` and replace files without ever leaving a half-written one. This is a library, so "working" means the check below runs with the project's own interpreter. Nothing here needs the person except knowing which project.

1. Check what is present.
   - Find the project (the folder with `pyproject.toml` or `requirements.txt`); if the user did not say which, ask: "어느 프로젝트에 넣을까요? 폴더 위치를 알려주세요." Do not install into the system Python.
   - `uv --version` prints a version. If not: `curl -LsSf https://astral.sh/uv/install.sh | sh`, then `export PATH="$HOME/.local/bin:$PATH"`.
   - The project's interpreter is Python 3.9 or newer; no venv yet: `uv venv` in the project folder.
2. Install into the project. The PyPI name is `feno-atomic-write` (the import name stays `atomic_write`; `pip install atomic-write` is a different, unrelated package):
   `uv add feno-atomic-write` (uv-managed project) or `uv pip install feno-atomic-write` (plain venv). No dependencies.
3. Prove it, in a scratch directory (`cd $(mktemp -d)`), with the project's interpreter:
   ```sh
   python - <<'PY'
   import os
   from atomic_write import write_text
   write_text("owner.lock", "4242", overwrite=False)
   try:
       write_text("owner.lock", "5151", overwrite=False)
   except FileExistsError as error:
       print("FileExistsError:", error.filename)
   print(open("owner.lock").read(), sorted(os.listdir(".")))
   PY
   ```
   Success prints `FileExistsError: owner.lock`, then `4242 ['owner.lock']`. Delete the scratch directory afterwards.
4. If it fails, in this order:
   - `ModuleNotFoundError: atomic_write`: the install used another interpreter, or you installed the unrelated `atomic-write` package; install `feno-atomic-write` into the interpreter you run.
   - `externally-managed-environment` from pip: you used the system Python; use the project's venv.
   - An `ImportError` naming a function: the other package's API; uninstall it and install `feno-atomic-write`.

## Layout

- `python/atomic_write/__init__.py`: the whole library. Every function delegates to
  one private `_publish`, so a change to the write path happens once.
- `tests/test_atomic_write.py`: the contract suite. It runs in under a second and
  needs nothing but the standard library and pytest.
- `pyproject.toml`: packaging. `package-dir` points at `python/`.
- `docs/diagrams/`: the README picture (PNG, SVG for older links) and its description (JSON).
- `public.json`: the file list exported to the public repository.

## Test

```sh
python3 -m pytest tests -q
```

Run the suite from this directory. The test module adds `python/` to `sys.path`
itself, so no install is needed.

## Implementation rules

- Keep one write path. `write_text`, `write_bytes`, `write_json`, `Staged` and
  `atomic_path` all publish through the same private `_publish`; do not give one
  of them its own temporary-file handling.
- Create the temporary file with its final mode. `os.open(..., O_CREAT | O_EXCL,
  mode)` receives the permission, and `os.fchmod` only runs when a mode is known.
  Never create the file first and chmod it afterwards: that is the window this
  library exists to close.
- The temporary file lives in the destination's own directory. `os.replace` is
  only atomic within one filesystem, and `<destination>.tmp` is not unique per
  writer.
- Pass `src_dir_fd`/`dst_dir_fd` to `os.replace` and `os.link` only when a
  `dir_fd` was supplied. A plain path write must call `os.replace(source,
  destination)` with two positional arguments, because callers and tests wrap
  `os.replace` with a two-argument function.
- A failed write leaves the destination untouched and removes the temporary file.
  The `finally` block is the only place that unlinks, and it must tolerate the
  file already being gone.
- `write_json` serializes before it touches the filesystem. A `TypeError` from
  `json.dumps` must not leave a partial file.
- Keep `durability="file+directory"` the default. A caller opts down to `file` or
  `none` explicitly.
- Keep `follow_symlinks=True` the default. `False` replaces the link itself and
  exists for callers that publish an entry another process may have swapped for a
  link.
- Do not add a lock. Callers that need a read-modify-write cycle own their lock;
  this library publishes one complete file.

## Code review rules

A change is a real defect when it:

- lets a reader observe a partially written destination;
- leaves a temporary file behind after a failed write;
- creates the temporary file with wider permissions than its final mode;
- makes `overwrite=False` overwrite an existing file, or lets two racing
  creators both succeed;
- changes what `durability` levels do, or silently skips the fsync the default
  promises;
- breaks the rule that a plain path write calls `os.replace` with two arguments;
- adds a dependency.

Not defects: wording, formatting, type annotations, comment style, requested extra
tests, or a renamed private helper.

## Do not

- Do not publish to PyPI or create the public repository without owner review.
- Do not put real home paths, hostnames, credentials or account data in the README,
  the diagrams or the tests.
- Do not edit the picture files by hand; the maintainer draws them from the JSON description.
