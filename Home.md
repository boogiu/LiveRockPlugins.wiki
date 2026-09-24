# LiveRockPlugins 인계

다른 컴퓨터에서 이 저장소 작업을 이어받기 위한 문서다. 현재 릴리스는 `0.4.0`이며, 이
마켓플레이스는 codex(Codex CLI)와 Claude Code를 함께 지원한다.

## 어디에 무엇이 있나

| 무엇 | 어디 | 성격 |
| --- | --- | --- |
| 작업 규칙 (승인·문서·범위·검증·금지·보고) | 저장소 `AGENTS.md` | **최우선.** 이 위키보다 우선한다 |
| 스킬 작성 규격과 제출 전 점검표 11항목 | 저장소 `plugins/liverock-toolkit/references/skill-authoring.md` | 스킬 작업의 합격 기준 |
| 실측 기록 | 저장소 `MEASUREMENTS.md` | 이미 잰 값. 다시 재지 않기 위해 읽는다 |
| **현재 상태** | **이 위키** | 바뀌면 덮어쓴다 |
| **진행 로그** | **[이슈 #2](https://github.com/boogiu/LiveRockPlugins/issues/2)** | 덧붙이기만 한다 |

같은 내용을 두 곳에 두지 않는다. 위키는 규칙과 실측을 옮겨 적지 않고 가리키기만 한다.

## 위키 페이지

- **[독립 검토 환경](Review-Environment)** — 발동·실행 시험을 격리해서 돌리는 법
- **[마일스톤](Milestones)** — 지금까지 한 것과 다음에 할 것
- **[염두에 둘 문제](Known-Issues)** — 모르고 들어가면 시간을 버리는 것들

## 이어받을 때 첫 행동

1. `AGENTS.md`를 읽는다. 운영 규칙이 전부 거기 있고 이 위키보다 우선한다.
2. `MEASUREMENTS.md`를 읽는다. 이미 잰 것을 다시 재지 않기 위해서다.
3. 이 위키의 세 페이지를 읽는다.
4. [이슈 #2](https://github.com/boogiu/LiveRockPlugins/issues/2)의 댓글을 시간순으로 읽는다.
5. **사용자에게 무엇을 할지 받는다. 받기 전에 코드를 고치지 않는다.**

## 갱신하는 법

위키는 별도 git 저장소다.

```bash
git clone https://github.com/boogiu/LiveRockPlugins.wiki.git
# 고친 뒤
git commit -am "..." && git push
```

진행 로그는 이슈에 덧붙인다.

```bash
gh issue comment 2 --body "..."
```

**파일 이름은 ASCII로 둔다.** 다른 컴퓨터에서 클론할 때 한글 파일명이 깨질 여지를 없애기
위해서다. 화면에 보이는 제목은 본문 첫 줄과 사이드바가 정한다.
