# my_claude_skills

Claude Code용 스킬 모음입니다. 이 저장소를 Claude Code(클라우드 세션 또는 로컬)로 열면 `.claude/` 안의 스킬이 자동으로 로드됩니다.

| 스킬 | 하는 일 | 출처 |
|---|---|---|
| agent-browser | 실제 브라우저 조작 (클릭, 탐색, 정보 수집, 테스트) | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) |
| find-skills | 하고 싶은 일에 맞는 스킬 찾기 | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| gsd (Get Shit Done) | 작업을 잘게 쪼개 긴 작업에서도 길을 잃지 않게 함 (`/gsd-new-project` 등) | [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) v1.42.3 |
| mcp-builder | 외부 도구/API를 Claude와 연결하는 MCP 서버 만들기 | [anthropics/skills](https://github.com/anthropics/skills) |

### Anthropic 공식 스킬 ([anthropics/skills](https://github.com/anthropics/skills), Apache 2.0)

| 스킬 | 하는 일 |
|---|---|
| frontend-design | AI티 안 나는 완성도 높은 웹 UI 디자인 |
| canvas-design | 포스터·그림 등 시각 디자인 (PNG/PDF) |
| algorithmic-art | p5.js 기반 생성 예술 |
| theme-factory | 문서·슬라이드에 테마(색/폰트) 적용 |
| brand-guidelines | 브랜드 색상·타이포그래피 적용 |
| web-artifacts-builder | React/Tailwind 기반 복잡한 웹 아티팩트 |
| webapp-testing | Playwright로 로컬 웹앱 테스트 |
| docx / xlsx / pptx / pdf | Word·Excel·PowerPoint·PDF 파일 생성/편집 |
| doc-coauthoring | 문서 공동 작성 워크플로 |
| internal-comms | 사내 공지·보고서 작성 |
| slack-gif-creator | 슬랙용 GIF 만들기 |
| skill-creator | 새 스킬 만들기·개선 |
| claude-api | Claude API 사용 가이드 |
| academy-guide, discernment-nudge | Anthropic 학습/판단 보조 |

## 필요 프로그램

- **agent-browser**는 CLI가 있어야 동작합니다: `npm i -g agent-browser`
  (로컬 컴퓨터에서는 이어서 `agent-browser install`로 Chrome 설치)
- **gsd** 훅은 `node`가 PATH에 있어야 합니다.

## 다른 프로젝트에서 쓰려면

`.claude/` 폴더를 해당 프로젝트에 복사하거나, `.claude/skills/*` 를 `~/.claude/skills/` 에 복사하면 모든 프로젝트에서 쓸 수 있습니다.
