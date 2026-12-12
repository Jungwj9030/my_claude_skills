# my_claude_skills

Claude Code용 스킬 모음입니다. 이 저장소를 Claude Code(클라우드 세션 또는 로컬)로 열면 `.claude/` 안의 스킬이 자동으로 로드됩니다.

| 스킬 | 하는 일 | 출처 |
|---|---|---|
| agent-browser | 실제 브라우저 조작 (클릭, 탐색, 정보 수집, 테스트) | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) |
| find-skills | 하고 싶은 일에 맞는 스킬 찾기 | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| gsd (Get Shit Done) | 작업을 잘게 쪼개 긴 작업에서도 길을 잃지 않게 함 (`/gsd-new-project` 등) | [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) v1.42.3 |
| mcp-builder | 외부 도구/API를 Claude와 연결하는 MCP 서버 만들기 | [anthropics/skills](https://github.com/anthropics/skills) |

## 필요 프로그램

- **agent-browser**는 CLI가 있어야 동작합니다: `npm i -g agent-browser`
  (로컬 컴퓨터에서는 이어서 `agent-browser install`로 Chrome 설치)
- **gsd** 훅은 `node`가 PATH에 있어야 합니다.

## 다른 프로젝트에서 쓰려면

`.claude/` 폴더를 해당 프로젝트에 복사하거나, `.claude/skills/*` 를 `~/.claude/skills/` 에 복사하면 모든 프로젝트에서 쓸 수 있습니다.
