# Brand Story Coach — Claude Code Marketplace

『무기가 되는 스토리』(StoryBrand) 기반 브랜드 메시지 설계 코치를 Claude Code 플러그인으로 제공.

## 설치 (Claude Code)

```
/plugin marketplace add wonyoungseong/brand-story-coach-marketplace
/plugin install brand-story-coach@brand-story-coach-marketplace
```

설치 후 Claude Code를 재시작하면, "스토리브랜드 / 브랜드각본 / 킬링한줄 / 메시지가 안 먹혀"
같은 말에 코치가 자동 발동한다.

## 확인
```
/plugin            (Installed 탭에서 brand-story-coach 확인)
```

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

## 업데이트
스킬을 고친 뒤 `plugin.json`의 `version`을 올리고 push → Claude Code에서
`/plugin update brand-story-coach@brand-story-coach-marketplace`
(안 되면 uninstall 후 reinstall, 재시작)
