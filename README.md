# Brand Story Coach — Claude Code Marketplace

『무기가 되는 스토리』(StoryBrand) 기반 브랜드 메시지 설계 코치를 Claude Code 플러그인으로 제공.

---

## 사전 준비 (처음 쓰는 PC)

1. **Claude Code 설치** — 플러그인 기능을 지원하는 버전이어야 한다.
   ```
   npm install -g @anthropic-ai/claude-code
   ```
   이미 깔려 있으면 최신으로 업데이트: `claude update`
2. 터미널에서 `claude` 실행 → 로그인.
3. 이 marketplace는 **public GitHub repo**라서 추가로 git/gh 로그인은 필요 없다.
   (Claude Code가 GitHub에서 직접 읽어온다.)

---

## 설치 (3단계)

Claude Code 프롬프트 입력창에 **한 줄씩** 그대로 친다.

```
/plugin marketplace add wonyoungseong/brand-story-coach-marketplace
```
```
/plugin install brand-story-coach@brand-story-coach-marketplace
```
```
/reload-plugins
```

> 설치가 끝나면 Claude Code가 `Run /reload-plugins to apply` 라고 안내한다.
> `/reload-plugins`를 치거나 Claude Code를 재시작하면 적용된다.

---

## 발동 확인

설치 후 입력창에 아래처럼 치면 코치가 자동으로 켜진다.

```
킬링한줄 만들어줘
```

"스토리브랜드 / 브랜드각본 / 킬링한줄 / 메시지가 안 먹혀 / 웹사이트 카피"
같은 말이면 모두 트리거된다. 설치 목록 확인은:

```
/plugin            (Installed 탭에서 brand-story-coach 확인)
```

---

## 문제 해결

| 증상 | 원인 / 해결 |
|------|-------------|
| `marketplace add` 에서 에러 | repo가 private면 못 읽는다 → GitHub에서 **public**인지 확인 |
| 설치했는데 발동 안 함 | `/reload-plugins` 실행 또는 Claude Code 재시작 |
| 옛 버전이 뜸 | `/plugin update brand-story-coach@brand-story-coach-marketplace` |
| 그래도 안 되면 | `/plugin uninstall` 후 위 설치 3단계 재실행 |

---

## 구조
```
brand-story-coach-marketplace/
├── .claude-plugin/
│   └── marketplace.json          # 마켓플레이스 카탈로그
└── plugins/
    └── brand-story-coach/
        ├── .claude-plugin/
        │   └── plugin.json        # 플러그인 매니페스트
        ├── skills/
        │   └── brand-story-coach/
        │       ├── SKILL.md       # 진입점(자동발동)
        │       ├── 01_brainstorming.md
        │       ├── 02_methodology.md
        │       ├── 03_planning.md
        │       ├── 04_execution.md          # SB7 7요소 핵심
        │       ├── 04b_progress_check.md
        │       ├── 05_trust_checklist.md
        │       ├── 06_roadmap_toolkit.md    # 작성 메뉴
        │       └── CHANGELOG.md              # 검증 기록
        └── README.md
```

---

## 업데이트 (스킬을 고쳤을 때)

1. `plugins/brand-story-coach/skills/...` 내용 수정
2. `plugins/brand-story-coach/.claude-plugin/plugin.json`의 `version` 올림
3. `git add -A && git commit -m "..." && git push`
4. 사용자 쪽 Claude Code에서:
   ```
   /plugin update brand-story-coach@brand-story-coach-marketplace
   ```
   (안 되면 uninstall 후 reinstall, 그 후 `/reload-plugins`)
