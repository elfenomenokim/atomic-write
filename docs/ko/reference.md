# atomic-write 레퍼런스

[README](https://github.com/elfenomenokim/atomic-write/blob/main/README.ko.md) · [English](https://github.com/elfenomenokim/atomic-write/blob/main/docs/reference.md)

`from atomic_write import write_text, write_bytes, write_json, atomic_path`로 씁니다. PyPI 이름은 `feno-atomic-write`입니다.

## `write_text(path, text, *, encoding="utf-8", errors=None, newline=None, mode=None, overwrite=True, durability="file+directory", dir_fd=None, follow_symlinks=True) -> int`

`text`를 쓰고 쓴 글자 수를 돌려줍니다.

## `write_bytes(path, data, *, mode=None, overwrite=True, durability="file+directory", dir_fd=None, follow_symlinks=True) -> int`

`bytes`, `bytearray`, `memoryview`를 받고 쓴 바이트 수를 돌려줍니다.

## `write_json(path, value, **kwargs) -> int`

파일을 만지기 전에 `json.dumps`로 직렬화합니다. 그래서 인코딩할 수 없는 값은
파일을 건드리지 않습니다. `indent`(기본 2), `sort_keys`(기본 `False`),
`ensure_ascii`(기본 `False`), `allow_nan`(기본 `True`),
`separators`(기본은 표준 라이브러리 기본값), `default`(`json.dumps`와 같음),
`newline`(기본 `"\n"`, 없애려면 `None`)을 받습니다.
나머지 인자는 `write_text`로 넘어갑니다.

## `atomic_path(path, **kwargs)`

블록이 정상 종료하면 파일을 교체하고, 예외가 나면 버리는 컨텍스트 매니저입니다.

```python
from atomic_write import atomic_path

with atomic_path("report.md") as staged:
    for row in rows:
        staged.write(row + "\n")
# 반복이 끝났을 때만 report.md가 교체됩니다.
```

`binary=True`를 주면 바이트 스트림을 받습니다. 조각 복사, zip 파일, 업로드에 씁니다.
`staged.path`는 임시 파일 이름이고, `staged.sync()`는 임시 파일을 flush·fsync합니다.
그래서 게시하기 전에 쓴 내용이나 대상 파일이 그대로인지 확인할 수 있습니다.
블록 안에서 `staged.discard()`를 부르면 게시하지 않고 이전 파일을 남깁니다.

```python
import shutil, zipfile

with open(source, "rb") as src, atomic_path(target, binary=True, mode=0o600) as staged:
    shutil.copyfileobj(src, staged)
    staged.sync()
    if not zipfile.is_zipfile(staged.path):
        staged.discard()  # target은 이전 바이트를 유지합니다
```

## 계약

| 인자 | 값 | 의미 |
|---|---|---|
| `overwrite` | `True` (기본) | 기존 파일을 교체합니다 |
| | `False` | 새 파일로만 게시하고, 있으면 `FileExistsError`입니다. `os.link`를 쓰므로 동시에 만든 둘 중 하나만 성공합니다 |
| `durability` | `none` | fsync 없음. 크래시로 새 파일을 잃을 수 있습니다 |
| | `file` | 이름 변경 전에 새 바이트를 fsync합니다 |
| | `file+directory` (기본) | 디렉터리까지 fsync해서 이름 변경이 크래시를 견딥니다 |
| | `full` | `file+directory`에 더해 macOS `F_FULLFSYNC`로 드라이브 캐시가 아닌 저장 매체까지 기록합니다 |
| `mode` | `int` 또는 `None` | `None`이면 기존 파일 권한을 유지하고, 새 파일은 umask를 뺀 `0o666`입니다 |
| | `"umask"` | 기존 권한과 상관없이 매번 umask를 뺀 `0o666`을 씁니다. 평범한 `open(path, "w")`와 같습니다 |
| `dir_fd` | `int` 또는 `None` | 열어 둔 디렉터리 디스크립터 기준으로 쓰고, 이름 변경도 같은 디스크립터로 합니다 |
| `follow_symlinks` | `True` (기본) | 링크의 대상 파일을 교체하고 링크는 남깁니다 |
| | `False` | 링크 자체를 교체합니다 |

쓰기가 실패하면 일부 바이트가 게시되지 않습니다. 대상 파일은 이전 내용을 그대로
가지고, 임시 파일은 지워집니다. 직렬화는 파일을 만지기 전에 끝납니다.

같은 경로에 쓰는 두 작성자는 임시 이름을 공유하지 않습니다. 그래서 중첩되거나
동시에 일어난 쓰기가 다른 작성자가 채우고 있는 파일을 게시할 수 없습니다.
임시 파일은 프로세스의 작업 폴더와 상관없이 항상 대상 옆에 만듭니다(launchd 작업은
작업 폴더가 `/`입니다).

디렉터리를 fsync할 수 없는 파일 시스템(SMB, FUSE의 `EINVAL`·`ENOTSUP`)에서는 디렉터리
fsync를 건너뜁니다. 그 시점에는 이미 이름 변경이 끝났기 때문입니다.

## 플랫폼

- 테스트는 macOS arm64(CPython 3.12), Ubuntu 24.04 arm64(CPython 3.12), Windows 11
  (CPython 3.10)에서 모두 통과합니다.
- Windows에는 POSIX 권한 비트와 `dir_fd`가 없고 디렉터리 fsync도 할 수 없습니다.
  그래서 `mode`는 읽기 전용 여부만 바꾸고, 디렉터리 동기화는 생략하며, 해당 기능
  테스트는 Windows에서 건너뜁니다.
- Windows는 다른 프로세스가 열어 둔 파일을 교체하지 못합니다. 이때 약 1초 동안
  교체를 다시 시도한 뒤에도 안 되면 `PermissionError`를 냅니다.
- `write_text`는 Python 텍스트 모드를 쓰므로 Windows에서 `newline=None`이면 `open()`처럼
  `\r\n`을 씁니다. 모든 플랫폼에서 같은 바이트가 필요하면 `newline="\n"`을 넘기세요.
- `dir_fd`는 격리 도구이지 샌드박스가 아닙니다. `..`이 들어간 이름은 커널이 그대로
  해석합니다. 이름은 넘기기 전에 검증하세요.

## 한계

- 파일 하나를 씁니다. 디렉터리 트리, 매니페스트와 그 구성원, 여러 파일 트랜잭션은
  다루지 않습니다.
- 잠그지 않습니다. 읽고-고쳐-쓰는 주기가 필요하면 호출하는 쪽이 잠금을 소유합니다.
- 상위 디렉터리를 만들지 않습니다. 없으면 `FileNotFoundError`가 납니다.
- 쓴 바이트를 다시 읽어 검증하지 않습니다. `atomic_path`와 `staged.sync()`로
  호출하는 쪽이 게시 전에 확인할 수 있습니다.

## 기여

[CONTRIBUTING.md](CONTRIBUTING.md)를 보세요. 테스트는 이렇게 실행합니다.

```sh
python3 -m pytest tests -q
```

## 라이선스

[MIT](LICENSE)

## 운영체제별 차이

- 테스트는 macOS, Ubuntu, Windows에서 돌립니다.
- Windows에는 POSIX 권한 비트와 `dir_fd`가 없고 디렉터리를 fsync할 수 없습니다.
  `mode`는 읽기 전용 비트만 바꾸고, 디렉터리 sync는 건너뜁니다.
- Windows는 다른 프로세스가 열어 둔 파일의 교체를 거부합니다. 1초쯤 다시 시도한 뒤
  `PermissionError`를 냅니다.
- `write_text`는 Python 텍스트 모드를 써서 Windows에서 `newline=None`이면
  `\r\n`으로 씁니다. 운영체제와 무관하게 같은 바이트가 필요하면 `newline="\n"`을 줍니다.
- `dir_fd`는 범위를 좁히는 도구이지 샌드박스가 아닙니다. 이름의 `..`는 커널이 그대로
  따라갑니다. 넘기기 전에 이름을 검사하세요.

## 한계

- 파일 하나를 씁니다. 폴더 전체나 여러 파일을 묶은 트랜잭션은 다루지 않습니다.
- 잠금이 없습니다. 읽고 고쳐 쓰는 작업은 호출하는 쪽이 잠가야 합니다.
- 상위 폴더를 만들지 않고, `open()`처럼 `~`를 풀지 않습니다. `FileNotFoundError`가 납니다.
- 쓴 바이트를 다시 읽어 확인하지 않습니다. `atomic_path`의 `staged.sync()`로 게시 전에
  직접 확인할 수 있습니다.
- 게시하면 그 경로에 새 파일이 놓입니다. 옛 파일의 하드 링크는 옛 내용을 그대로
  가리키고, 확장 속성과 ACL은 옮겨지지 않으며, 새 파일의 소유자는 쓴 사용자입니다.
- 쓰는 도중에 프로세스가 강제 종료되거나 전원이 나가면 같은 폴더에
  `.<이름>.<16진수 32자>.tmp` 파일이 남을 수 있습니다. 대상 파일은 영향이 없고,
  쓰는 프로그램이 없을 때 지우면 됩니다.
- `overwrite=False`는 하드 링크로 게시합니다. exFAT처럼 하드 링크가 없는 파일 시스템에서는
  `OSError`(`Operation not supported`)가 나고 아무것도 쓰지 않습니다.

## 다른 도구

- `os.replace`(표준 라이브러리)는 이름 바꾸기 한 단계만 합니다. 임시 파일, flush, fsync,
  권한, 뒷정리는 직접 해야 합니다. 이미 갖춰 두었다면 이것으로 충분합니다.
- [safer](https://github.com/rec/safer)는 `open()`, 소켓, 함수를 감싸서 블록이 실패하면
  아무것도 쓰지 않습니다. Python 3.10 이상이 필요합니다. 파일 말고도 `open()` 같은
  객체로 다루고 싶다면 이쪽이 맞습니다.
- [python-atomicwrites](https://github.com/untitaker/python-atomicwrites)는 원자적 교체와
  `overwrite=False`를 제공합니다. 저장소는 2022년 7월에 아카이브되었습니다.
