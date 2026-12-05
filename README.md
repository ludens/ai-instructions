# ai-instructions

여러 AI 도구에 넣을 전역 작업 지침의 원본 저장소.

`instructions/core.md` 하나가 공통 규칙을 갖고, 도구별 차이만 델타 파일로 분리한다. 같은 규칙을 여러 파일에 복사하지 않는다.

## 구조

```
AGENTS.md                      이 repo 작업용 메타 지침 (배포 대상 아님)
README.md                      구조·배포 요약
instructions/
  core.md                      모든 도구 공통 규칙
  hermes-user.md               Hermes 사용자 선호 (한국어, caveman)
.agents/skills/sync-ai-instruction/SKILL.md   배포표·보존 목록·절차 (단일 소스)
```

## 배포

배포표·보존 대상·절차는 `.agents/skills/sync-ai-instruction/SKILL.md`가 단일 소스다. 사람용 요약:

- `core.md`를 pi·opencode·Hermes·Claude Code 지침 파일에 반영한다.
- `hermes-user.md`는 Hermes `~/.hermes/memories/USER.md`에만 단독 배포한다.
- 대상의 도구 전용 블록은 바이트 그대로 보존한다.
- 삭제·충돌은 사용자 승인 후에만 처리한다. 통째 덮어쓰기 금지.

repo가 없으면 스킬에 적힌 GitHub raw URL로 원본을 받는다.

## 규칙

- 문서는 한국어로 작성하되 코드·명령어·고유명사는 원문 유지
- 상황별 절차(TDD, 디버깅 등)는 별도 스킬 파일로 분리
