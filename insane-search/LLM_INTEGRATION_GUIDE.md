# LLM Integration Guide for insane-search

이 문서는 LLM 또는 에이전트가 `insane-search` 스킬을 다른 모듈에 통합할 때 따라야 하는 지침이다.

## 1. 통합 목표를 먼저 고른다

- Claude Code 플러그인 루트가 필요하면 `export/claude/` 전체를 사용한다.
- Codex CLI 플러그인 루트가 필요하면 `export/codex-cli/` 전체를 사용한다.
- 기존 agents 모듈의 `plugins/` 아래에 붙일 목적이면 `export/agents-module-template/` 구조를 참고한다.

## 2. 스킬 폴더는 항상 통째로 복사한다

반드시 아래 묶음을 하나의 단위로 유지한다.

```text
skills/insane-search/
  SKILL.md
  agents/openai.yaml
  references/*.md
```

`SKILL.md`만 복사하면 상세 플랫폼 전략을 잃는다. `references/`만 복사하면 트리거 메타데이터를 잃는다. `agents/openai.yaml`은 필수 실행 파일은 아니지만 스킬 목록과 UI 노출에 필요하므로 같이 유지한다.

## 3. Claude Code용 배치

Claude Code 플러그인 루트에는 다음 구조가 있어야 한다.

```text
<plugin-root>/
  .claude-plugin/plugin.json
  skills/insane-search/SKILL.md
  skills/insane-search/agents/openai.yaml
  skills/insane-search/references/*.md
```

이 export에서는 `<plugin-root>`로 `export/claude/`를 그대로 사용할 수 있다.

다른 모듈에 넣는 경우에는 `plugins/insane-search/` 같은 실제 플러그인 루트 아래에 `.claude-plugin/`과 `skills/`를 같이 둔다.

Claude Code 플러그인 마켓플레이스에 올릴 때는 해당 플러그인 루트가 포함된 저장소를 등록한 뒤 플러그인을 설치한다.

```text
/plugin marketplace add <plugin-marketplace-repo-url>
/plugin install insane-search
```

## 4. Codex CLI용 배치

Codex CLI 플러그인 루트에는 다음 구조가 있어야 한다.

```text
<plugin-root>/
  .codex-plugin/plugin.json
  skills/insane-search/SKILL.md
  skills/insane-search/agents/openai.yaml
  skills/insane-search/references/*.md
```

로컬 마켓플레이스로 노출하려면 마켓플레이스 루트에 다음 파일도 둔다.

```text
<marketplace-root>/
  .agents/plugins/marketplace.json
```

`marketplace.json`의 `plugins[].source.path`는 마켓플레이스 루트 기준 상대 경로다.

- `export/codex-cli/`를 루트로 쓰면 `source.path`는 `./`가 맞다.
- 기존 agents 모듈에 `plugins/insane-search/`로 넣으면 `source.path`는 `./plugins/insane-search`가 맞다.

Codex CLI에 스킬 폴더를 직접 등록하려면 다음처럼 복사한다.

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
New-Item -ItemType Directory -Force (Join-Path $codexHome "skills") | Out-Null
Copy-Item -Recurse -Force ".\export\codex-cli\skills\insane-search" (Join-Path $codexHome "skills\insane-search")
```

Codex CLI 로컬 마켓플레이스로 등록하려면 `export/codex-cli/`를 현재 디렉터리로 두고 다음 명령을 사용한다.

```bash
codex marketplace add .
```

검색이 필요한 작업에서는 Codex CLI를 `--search` 옵션으로 시작한다.

```bash
codex --search
codex exec --search "Use insane-search to retrieve this blocked URL: https://example.com"
```

## 5. 기존 agents 모듈에 포함하는 절차

1. `export/agents-module-template/plugins/insane-search/`를 대상 모듈의 `plugins/insane-search/`로 복사한다.
2. 대상 모듈에 `.agents/plugins/marketplace.json`이 없으면 `export/agents-module-template/.agents/plugins/marketplace.json`을 복사한다.
3. 대상 모듈에 marketplace가 이미 있으면 `plugins[]`에 아래 항목만 병합한다.

```json
{
  "name": "insane-search",
  "source": {
    "source": "local",
    "path": "./plugins/insane-search"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Research"
}
```

4. 이미 같은 이름의 플러그인이 있으면 중복 추가하지 말고 기존 항목의 `source.path`만 실제 위치에 맞춘다.
5. `skills/insane-search/references/` 파일 개수가 12개인지 확인한다.

## 6. LLM이 스킬을 사용할 때의 로딩 규칙

에이전트는 `insane-search`가 필요한 요청을 받으면 다음 순서로 읽는다.

1. `skills/insane-search/SKILL.md`를 먼저 읽어 트리거와 Phase 0~3 절차를 파악한다.
2. 요청 플랫폼에 맞는 `references/*.md`만 추가로 읽는다.
3. 플랫폼이 명확하지 않거나 일반 차단/403/WAF 문제이면 `references/fallback.md`를 읽는다.
4. YouTube, Vimeo, TikTok 등 미디어 URL이면 `references/media.md`를 읽는다.
5. X/Twitter, Naver, Reddit, RSS, TLS 우회, Playwright 브라우저 접근 등은 해당 이름의 reference 문서를 읽는다.

## 7. 수정 시 주의사항

- `SKILL.md` frontmatter의 `name: insane-search`는 바꾸지 않는다.
- description은 트리거에 직접 쓰이므로 줄이거나 플랫폼 키워드를 제거하지 않는다.
- reference 파일명은 `SKILL.md` 링크와 연결되어 있으므로 이름을 바꾸지 않는다.
- 복사본을 수정했다면 Claude용, Codex용, agents-module-template용 복사본이 서로 달라지지 않았는지 확인한다.
- 파일은 UTF-8로 유지한다.
