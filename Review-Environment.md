# 독립 검토 환경

발동·실행 시험을 **실제 codex 홈에서 하지 않는다.** 다른 플러그인이 같은 이름의
오케스트레이션 스킬을 갖고 있으면 어느 쪽이 떴는지 가려지지 않는다.

`CODEX_HOME` 환경변수가 codex의 설정·플러그인·인증·세션을 통째로 그 디렉터리로 옮긴다.
이것으로 실제 홈을 건드리지 않고 격리한다.

```text
<테스트 루트>/
├── repo/         이 저장소의 클론
├── codex-home/   격리된 CODEX_HOME
└── sync.ps1      가져오기 + 플러그인 재설치
```

## 구성 순서

1. 저장소를 `repo/`에 클론한다.
2. `codex-home/`을 만들고 `CODEX_HOME`을 거기로 두고 codex를 띄운다.
   **첫 실행은 로그인 화면부터 시작한다** — 인증은 `CODEX_HOME`마다 따로다. 이어서
   업데이트 안내 · 디렉터리 신뢰 · 샌드박스 선택 화면이 차례로 나온다.
3. 마켓플레이스를 등록하고 플러그인을 설치한다.
   ```
   codex plugin marketplace add <repo 경로>
   codex plugin add liverock-toolkit@liverock
   ```
4. `sync.ps1`은 `git pull` 후 `codex plugin add`를 다시 부르는 것이면 충분하다.

cmd.exe 터미널에서는 `set CODEX_HOME=...` 문법을 쓴다.

## Claude Code 격리

`CLAUDE_CONFIG_DIR`은 Claude Code의 전역 상태를 별도 경로로 격리하는 수단이다. 새 격리
경로에서는 기존 홈의 마켓플레이스와 플러그인 목록이 보이지 않았고, 설치 뒤에는 격리 경로에
`.claude.json`, `settings.json`, `backups/`, `plugins/marketplaces/`, `plugins/cache/`,
`plugins/installed_plugins.json`, `plugins/known_marketplaces.json`이 생성됐다. 즉 전역 설정과
플러그인 등록·활성화 설정, 플러그인 캐시는 이 경로에 기록된다.

`claude auth status`는 격리 경로를 `configDirectory`로, 그 아래 `projects/`를
`projectsDirectory`로 표시하고 미로그인 상태를 반환했다. 따라서 세션 기록의 저장 위치는
선택됐지만, 실제 대화나 transcript를 만들어 저장되는지는 시험하지 않았다. 실제 로그인 상태와
OAuth·키체인의 저장 위치 또는 격리 여부도 확인하지 않았다.

### 구성 순서

1. 격리할 설정 경로를 만들고, 해당 터미널에서 `CLAUDE_CONFIG_DIR`을 그 경로로 설정한다.
2. 이 저장소의 Claude Code 마켓플레이스를 등록하고 사용자 범위로 플러그인을 설치한다.
   ```powershell
   $env:CLAUDE_CONFIG_DIR = '<격리 설정 경로>'
   claude plugin marketplace add <repo 경로>
   claude plugin install liverock-toolkit@liverock --scope user --json --yes
   ```
   위 등록·설치 뒤 격리 목록에는 `liverock` 마켓플레이스와
   `liverock-toolkit@liverock` 플러그인이 enabled 상태로 나타났고, 세부 목록에는 스킬 6개가
   표시됐다.

**Claude Code도 아래의 설치 캐시 경고가 같다.** 설치 메타데이터의 `installPath`는 저장소
원본이 아니라 격리 경로 아래의 버전별 `plugins/cache/`를 가리켰으며, 그 경로는 링크가 아닌
일반 디렉터리였다. 따라서 원본만 바꾸면 설치 캐시의 바이트는 바뀌지 않는다. 시험 전에는
플러그인을 update 또는 reinstall해야 하지만, 이 조사에서는 갱신 명령의 실제 효과를 실행해
확인하지 않았다.

프로젝트 `.claude/`, 관리형 설정, OS 키체인, `CLAUDE_CONFIG_DIR` 밖의 임시 파일은 이
시험에서 격리 대상인지 확인하지 않았다. 권한 설정도 `settings.json`이 생성되는 위치만
확인했을 뿐, permissions 항목을 설정하거나 실행하지 않았다.

## 반드시 알아야 할 것

**스킬은 저장소가 아니라 버전별 설치 캐시에서 로드된다.**
저장소만 고치고 시험하면 옛 판본이 돌고 결과가 무효가 된다. 이 세션에서 이것 때문에 시험
두 건을 버렸다. `codex plugin add` 재실행으로 **같은 버전에서도** 캐시가 갱신된다.
시험 전에 저장소와 설치본을 `diff -r`로 대조한다.

**Paseo 앱은 격리되지 않는다.**
`CODEX_HOME`은 codex CLI 상태만 가른다. 프로필과 워크스페이스는 PC에 하나뿐이라
프리셋을 `--apply`하면 실제 프로필이 바뀐다. 프리셋 시험은 백업과 롤백 확인이 먼저다.

**비관리자 샌드박스를 고르면 명령마다 승인 프롬프트가 뜬다. 고장이 아니다.**
실행 기록 디렉터리 생성과 `GRAPH.md` 쓰기에서도 뜬다.

## 시험을 설계할 때

**측정 대상을 억누르지 않는 안전장치를 골라야 한다.** 이전 측정 하나가 안전을 위해 넣은
"파일 읽지 마라 + 말만 하고 끝내라"가 위임 스킬의 발동 자체를 막아 무효가 됐다. 금지 대신
**파일이 필요 없는 질문**을 고르면 같은 안전을 얻으면서 측정이 산다.

위임 경로를 시험할 때는 "나눠서 돌려줘" 같은 명시적 위임 표현을 **빼고** 자연 발화로 준다.
그 표현을 쓰면 게이트가 통과시켰는지 표현이 밀어붙였는지 가려지지 않는다.
