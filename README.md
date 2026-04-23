# insane-search Export

이 폴더는 현재 저장소의 `skills/insane-search` 스킬을 다른 에이전트 모듈에 누락 없이 포함하기 위한 내보내기 묶음이다.

github (original)
https://github.com/fivetaku/insane-search



## 포함된 패키지

- `claude/`: Claude Code 플러그인 루트로 사용할 수 있는 독립 복사본
- `codex-cli/`: Codex CLI 플러그인/로컬 마켓플레이스 루트로 사용할 수 있는 독립 복사본
- `agents-module-template/`: 다른 agents 모듈에 `plugins/insane-search` 형태로 포함할 때의 예시 배치
- `FILE_STRUCTURE.md`: 전체 파일 구조와 각 파일의 역할
- `LLM_INTEGRATION_GUIDE.md`: LLM/에이전트가 이 스킬을 통합할 때 따라야 하는 지침

## 원칙

- `skills/insane-search` 아래 파일은 하나도 빠뜨리지 말고 통째로 복사한다.
- `SKILL.md`, `agents/openai.yaml`, `references/*.md`는 한 세트다.
- Claude용 패키지는 `.claude-plugin/plugin.json`을 루트에 둔다.
- Codex CLI용 패키지는 `.codex-plugin/plugin.json`을 루트에 두고, 로컬 마켓플레이스를 쓸 때는 `.agents/plugins/marketplace.json`을 함께 둔다.
- 다른 agents 모듈에 넣을 때는 marketplace의 `source.path`가 실제 플러그인 루트를 가리키도록 조정한다.
