<div align="center">

<img src="https://raw.githubusercontent.com/elfenomenokim/atomic-write/main/docs/logo.svg" width="96" height="96" alt="체크 표시가 있는 파일 아이콘">

# atomic-write

**파일을 고쳐 쓰다 멈춰도 원래 파일은 남습니다.**

[English](https://github.com/elfenomenokim/atomic-write/blob/main/README.md) · [설치](#설치) · [처음 쓰기](#처음-쓰기) · [레퍼런스](https://github.com/elfenomenokim/atomic-write/blob/main/docs/ko/reference.md)

[![PyPI](https://img.shields.io/pypi/v/feno-atomic-write?label=pypi)](https://pypi.org/project/feno-atomic-write/)
[![tests](https://github.com/elfenomenokim/atomic-write/actions/workflows/tests.yml/badge.svg)](https://github.com/elfenomenokim/atomic-write/actions/workflows/tests.yml)
[![license](https://img.shields.io/github/license/elfenomenokim/atomic-write)](https://github.com/elfenomenokim/atomic-write/blob/main/LICENSE)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elfenomenokim/atomic-write/main/docs/diagrams/write-path.ko.dark.png">
    <img src="https://raw.githubusercontent.com/elfenomenokim/atomic-write/main/docs/diagrams/write-path.ko.light.png" width="560" alt="새 내용은 같은 폴더의 임시 파일에 먼저 씁니다. 다 쓰면 파일을 한 번에 바꿉니다. 쓰다가 실패하면 원래 파일은 그대로 두고 임시 파일만 지웁니다.">
  </picture>
</p>

설정을 저장하던 프로그램이 중간에 죽으면 파일이 비거나 반만 남습니다. atomic-write는 새 내용을 옆에 다 쓴 다음에야 원래 파일과 바꿔 넣는 작은 Python 라이브러리입니다.

이럴 때 씁니다.

- 깨지면 안 되는 설정 파일이나 상태 파일을 저장할 때
- 토큰 파일을 다시 쓰면서 권한(`0600`)은 그대로 두고 싶을 때
- 두 프로세스 가운데 하나만 파일을 만들게 하고 싶을 때

## 왜 쓰나

- **한 줄이면 됩니다.** 임시 파일 만들기, 디스크에 쓰기, 이름 바꾸기, 뒷정리를 직접 짜지 않아도 됩니다.
- **쓰다 실패해도 원래 파일이 남습니다.** 예외가 나거나 디스크가 차거나 프로세스가 죽어도 내용이 그대로입니다.
- **권한과 링크가 유지됩니다.** `0600` 파일은 `0600`으로, 심볼릭 링크는 링크로 남습니다.
- **덮어쓰기를 막을 수 있습니다.** `overwrite=False`를 주면 먼저 만든 쪽의 파일이 남습니다.
- **더 설치할 것이 없습니다.** 순수 Python 3.9+이고 의존성이 없습니다. macOS, Linux, Windows에서 시험합니다.

표준 라이브러리나 다른 도구가 더 맞을 때도 있습니다. [비교](https://github.com/elfenomenokim/atomic-write/blob/main/docs/ko/reference.md#다른-도구)를 보세요.

## 설치

```sh
python3 -m venv .venv
.venv/bin/pip install feno-atomic-write
```

Windows PowerShell에서는 `py -m venv .venv` 다음에 `.venv\Scripts\pip install feno-atomic-write`를 실행하고, 파일은 `.venv\Scripts\python`으로 돌립니다. uv 프로젝트라면 `uv add feno-atomic-write`입니다. 코드에서는 `atomic_write`로 import합니다.

## 처음 쓰기

**1. 파일을 저장합니다.** 아래를 `save.py`로 저장하고 실행합니다. 출력은 없고 `state.json`이 생깁니다.

```python
from atomic_write import write_json

write_json("state.json", {"remaining": 42})
```

```sh
.venv/bin/python save.py
```

**2. 쓰다가 멈추는 코드를 만듭니다.** 아래를 `stop.py`로 저장합니다.

```python
from atomic_write import atomic_path

try:
    with atomic_path("state.json") as staged:
        staged.write('{"remaining": ')  # 파일 객체
        raise RuntimeError("stopped in the middle")
except RuntimeError as error:
    print(error)

print(open("state.json").read(), end="")
```

**3. 실행합니다**(Windows는 `.venv\Scripts\python stop.py`). 원래 파일이 그대로 남아 있습니다.

```sh
.venv/bin/python stop.py
```

```text
stopped in the middle
{
  "remaining": 42
}
```

텍스트와 바이트는 `write_text`, `write_bytes`로 씁니다. 자주 쓰는 옵션 두 가지입니다.

```python
from atomic_write import write_json, write_text

write_text("token", "abc123", mode=0o600)         # macOS·Linux에서는 나만 읽기
write_json("owner.json", {"pid": 4242}, overwrite=False)  # owner.json이 있으면 실패
```

## 알아 둘 것

- 폴더를 만들어 주지 않고 `~`도 풀어 주지 않습니다. `os.path.expanduser`를 쓰세요.
- 잠금이 없고 파일을 하나씩 씁니다. 읽고 고쳐 다시 쓰는 작업은 따로 잠그세요.
- 결과는 새 파일입니다. 하드 링크는 옛 내용을 가리키고, 확장 속성과 접근 목록(ACL)은 옮겨지지 않습니다.
- 프로세스를 강제로 끝내거나 전원이 나가면 `.이름.….tmp` 숨김 파일이 남을 수 있습니다.
- `overwrite=False`는 하드 링크가 필요해서 FAT, exFAT 드라이브에서는 실패합니다.
- 기본값은 파일과 폴더를 디스크에 씁니다. Mac에서 드라이브 캐시까지 비우려면 `durability="full"`을 주세요.
- Windows에서 다른 프로그램이 열어 둔 파일을 바꾸면 1초쯤 뒤 `PermissionError`가 납니다.

옵션과 운영체제별 차이는 [레퍼런스](https://github.com/elfenomenokim/atomic-write/blob/main/docs/ko/reference.md)에 모두 있습니다.

[변경 기록](https://github.com/elfenomenokim/atomic-write/blob/main/CHANGELOG.md) · [기여하기](https://github.com/elfenomenokim/atomic-write/blob/main/CONTRIBUTING.md) · [보안](https://github.com/elfenomenokim/atomic-write/blob/main/SECURITY.md) · [문제 알리기](https://github.com/elfenomenokim/atomic-write/issues/new/choose)

---

파일 하나라도 지켜 줬다면 [별](https://github.com/elfenomenokim/atomic-write)을 눌러 주세요. 다른 사람이 찾는 데 도움이 됩니다.

[MIT 라이선스](https://github.com/elfenomenokim/atomic-write/blob/main/LICENSE)
