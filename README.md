#develop

## 📝 커밋 규칙

**커밋 메시지는 영어로 작성한다.**

형식: `타입: 설명`
예: `feat: add voice input`

| 타입 | 언제 쓰나 |
|---|---|
| `start` | 프로젝트 첫 커밋 |
| `feat` | 새 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서만 변경 |
| `style` | 동작과 무관한 서식 (들여쓰기, 공백) |
| `refactor` | 기능 변화 없이 구조 개선 |
| `perf` | 성능 개선 |
| `test` | 테스트 추가·수정 |
| `build` | 빌드 설정, 의존성 |
| `ci` | 자동 검사·배포 설정 |
| `chore` | 그 밖의 잡일 |
| `revert` | 이전 커밋 되돌리기 |

## 🌿 브랜치 규칙

- 작업을 시작할 때 어떤 브랜치에서 작업할지 디스코드 서버에 메시지를 남기고 시작한다.
- `develop`에서 작업 브랜치를 만들어 개발한다. (예: `feature/voice-input`)
- 작업이 끝나면 PR(Pull Request, 머지 요청)을 만들어 `develop`에 머지한다.
- `main`과 `develop`에는 직접 푸시하지 않는다.
- `main`에는 최종본만 마지막에 `develop`에서 PR로 머지한다.

```bash
git switch develop
git pull
git switch -c feature/voice-input
# 작업 후 커밋
git push -u origin feature/voice-input
```

## 🔒 비밀 정보 규칙

- API 키와 비밀번호는 `.env`에만 넣고 커밋하지 않는다.
- 실수로 올렸다면 지우는 것으로 끝내지 말고 키를 바로 폐기하고 새로 발급한다.

## 📝 Commit Convention

**Commit messages must be written in English.**

Format: `type: description`
Example: `feat: add voice input`

| Type | When to use |
|---|---|
| `start` | First commit of the project |
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting that does not change behavior (indentation, whitespace) |
| `refactor` | Restructuring without changing features |
| `perf` | Performance improvement |
| `test` | Adding or updating tests |
| `build` | Build settings or dependencies |
| `ci` | Automated checks and deployment settings |
| `chore` | Other maintenance tasks |
| `revert` | Reverting a previous commit |

## 🌿 Branch Rules

- Before you start working, post a message on the Discord server saying which branch you will work on.
- Create a working branch from `develop` and build there. (e.g. `feature/voice-input`)
- When the work is done, open a Pull Request and merge it into `develop`.
- Do not push directly to `main` or `develop`.
- Only the final version goes into `main`, at the end, through a Pull Request from `develop`.

```bash
git switch develop
git pull
git switch -c feature/voice-input
# commit your work
git push -u origin feature/voice-input
```

## 🔒 Secrets

- Put API keys and passwords only in `.env`, and never commit it.
- If one gets pushed, deleting it is not enough: revoke the key right away and issue a new one.
