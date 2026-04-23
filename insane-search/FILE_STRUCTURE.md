# insane-search Export File Structure

## 전체 구조

```text
export/
  README.md
  FILE_STRUCTURE.md
  LLM_INTEGRATION_GUIDE.md
  claude/
    .claude-plugin/
      plugin.json
    LICENSE
    skills/
      insane-search/
        SKILL.md
        agents/
          openai.yaml
        references/
          cache-archive.md
          fallback.md
          jina.md
          json-api.md
          media.md
          metadata.md
          naver.md
          playwright.md
          public-api.md
          rss.md
          tls-impersonate.md
          twitter.md
  codex-cli/
    .codex-plugin/
      plugin.json
    .agents/
      plugins/
        marketplace.json
    LICENSE
    skills/
      insane-search/
        SKILL.md
        agents/
          openai.yaml
        references/
          cache-archive.md
          fallback.md
          jina.md
          json-api.md
          media.md
          metadata.md
          naver.md
          playwright.md
          public-api.md
          rss.md
          tls-impersonate.md
          twitter.md
  agents-module-template/
    .agents/
      plugins/
        marketplace.json
    plugins/
      insane-search/
        .claude-plugin/
          plugin.json
        .codex-plugin/
          plugin.json
        LICENSE
        skills/
          insane-search/
            SKILL.md
            agents/
              openai.yaml
            references/
              cache-archive.md
              fallback.md
              jina.md
              json-api.md
              media.md
              metadata.md
              naver.md
              playwright.md
              public-api.md
              rss.md
              tls-impersonate.md
              twitter.md
```

## 파일 역할

| 경로 | 역할 |
| --- | --- |
| `skills/insane-search/SKILL.md` | 스킬 트리거 메타데이터와 핵심 실행 절차. 반드시 포함한다. |
| `skills/insane-search/agents/openai.yaml` | Codex/OpenAI 계열 UI 노출용 메타데이터. 스킬 폴더와 함께 유지한다. |
| `skills/insane-search/references/*.md` | 플랫폼별 접근 전략 상세 문서. `SKILL.md`에서 필요 시 로드하도록 참조한다. |
| `.claude-plugin/plugin.json` | Claude Code 플러그인 등록 메타데이터. Claude 패키지 루트에 둔다. |
| `.codex-plugin/plugin.json` | Codex CLI 플러그인 등록 메타데이터. Codex 플러그인 루트에 둔다. |
| `.agents/plugins/marketplace.json` | Codex 로컬 마켓플레이스용 인덱스. `source.path`가 플러그인 루트를 가리켜야 한다. |
| `LICENSE` | 원본 MIT 라이선스. 배포/재사용 패키지에 포함한다. |

## 복사 검증 체크리스트

- `SKILL.md`가 각 패키지의 `skills/insane-search/` 아래에 존재한다.
- `references/`에 문서 12개가 모두 존재한다.
- `agents/openai.yaml`이 스킬 폴더 안에 존재한다.
- Claude 패키지 또는 플러그인 루트에는 `.claude-plugin/plugin.json`이 존재한다.
- Codex 패키지 또는 플러그인 루트에는 `.codex-plugin/plugin.json`이 존재한다.
- Codex 로컬 마켓플레이스를 쓰는 경우 `.agents/plugins/marketplace.json`의 `source.path`가 실제 위치와 일치한다.
