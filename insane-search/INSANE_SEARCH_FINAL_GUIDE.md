# insane-search 최종 가이드

## 목차

1. [문서 목적](#문서-목적)
2. [프로젝트 개요](#프로젝트-개요)
3. [제공 기능](#제공-기능)
4. [파일 구성](#파일-구성)
5. [설치 및 실행](#설치-및-실행)
6. [동작 방식](#동작-방식)
7. [사용 시나리오와 예시](#사용-시나리오와-예시)
8. [결과물 형식](#결과물-형식)
9. [LLM 통합 지침](#llm-통합-지침)
10. [의존성 및 도구](#의존성-및-도구)
11. [한계와 주의사항](#한계와-주의사항)
12. [검증 체크리스트](#검증-체크리스트)

## 문서 목적

이 문서는 `_guide` 폴더의 사용 설명, 초보자 가이드, Codex CLI 호환성 검토 내용을 취합한 최종 보고서다. `insane-search`를 Codex CLI, Claude Code, 또는 `SKILL.md`를 읽을 수 있는 다른 에이전트 모듈에 포함할 때 필요한 기능, 파일, 사용 예시, 기대 결과물을 한 문서에서 확인할 수 있게 정리했다.

## 프로젝트 개요

`insane-search`는 웹 애플리케이션이나 백엔드 서비스가 아니라 AI 에이전트용 검색/웹 접근 전략 스킬 패키지다. 일반 웹 접근이 403, WAF, 빈 SPA, 로그인 벽, 차단 응답으로 실패할 때 공개 API, Jina Reader, URL 변형, RSS, 캐시/아카이브, `curl_cffi` TLS 임퍼소네이션, `yt-dlp`, Playwright MCP 같은 방법을 단계적으로 시도하도록 안내한다.

핵심 스킬은 `skills/insane-search/SKILL.md`이고, 상세 기법은 `skills/insane-search/references/*.md`에 분리되어 있다. Codex CLI와 Claude Code 모두에서 사용할 수 있도록 플러그인 매니페스트도 포함한다.

## 제공 기능

| 기능 | 설명 | 주요 결과물 |
| --- | --- | --- |
| 막힌 URL 접근 전략 | 403, WAF, 빈 SPA, 차단 응답을 만났을 때 단계별 접근 방법을 고른다. | 본문 요약, 접근 성공/실패 사유, 다음 조치 |
| 키워드 기반 웹 검색 | X/Twitter, Reddit, Naver, Hacker News 등에서 키워드로 관련 URL을 찾는다. | 링크 목록, 작성자, 날짜, 요약 |
| 플랫폼별 공개 API 활용 | Reddit JSON, Hacker News API, arXiv Atom, Stack Exchange API 등 공개 엔드포인트를 사용한다. | 구조화된 검색 결과, 댓글/점수/메타데이터 |
| 미디어 메타데이터 및 자막 추출 | YouTube, Vimeo, Twitch, TikTok, SoundCloud 등은 `yt-dlp` 기반으로 처리한다. | 제목, 채널, 설명, 자막, 타임라인 요약 |
| HTML 메타데이터 추출 | 본문 전체 접근이 안 될 때 OGP, JSON-LD, Schema.org를 확인한다. | 제목, 설명, 이미지, 가격, 상품 정보 |
| RSS와 아카이브 확인 | `/rss`, `/feed`, Google News RSS, Wayback Machine, archive.today를 확인한다. | 최신 글 목록, 저장본 링크, 아카이브 기준 정보 |
| TLS 임퍼소네이션 | `curl_cffi`로 Safari, Chrome, Firefox 지문을 시도한다. | WAF 우회 가능성, 응답 본문, 실패 신호 |
| 브라우저 자동화 | Playwright MCP로 실제 브라우저 렌더링과 네트워크 요청을 확인한다. | DOM 텍스트, 숨은 JSON API 후보, 로그인/페이월 판정 |

## 파일 구성

```text
.
├── .claude-plugin/
│   └── plugin.json
├── .codex-plugin/
│   └── plugin.json
├── .agents/
│   └── plugins/marketplace.json
├── skills/
│   └── insane-search/
│       ├── SKILL.md
│       ├── agents/
│       │   └── openai.yaml
│       └── references/
│           ├── cache-archive.md
│           ├── fallback.md
│           ├── jina.md
│           ├── json-api.md
│           ├── media.md
│           ├── metadata.md
│           ├── naver.md
│           ├── playwright.md
│           ├── public-api.md
│           ├── rss.md
│           ├── tls-impersonate.md
│           └── twitter.md
└── _guide/
    ├── PROJECT_USAGE.md
    ├── INSANE_SEARCH_BEGINNER_GUIDE.md
    ├── INSANE_SEARCH_BEGINNER_GUIDE.html
    ├── CODEX_CLI_COMPATIBILITY_REPORT.md
    ├── INSANE_SEARCH_FINAL_GUIDE.md
    └── INSANE_SEARCH_FINAL_GUIDE.html
```

| 파일 | 역할 |
| --- | --- |
| `skills/insane-search/SKILL.md` | 스킬 트리거, 전체 접근 절차, 레퍼런스 선택 기준 |
| `skills/insane-search/agents/openai.yaml` | Codex/OpenAI 계열 UI 표시 메타데이터 |
| `skills/insane-search/references/fallback.md` | Phase 0~3 적응형 스케줄러와 실패 신호 |
| `skills/insane-search/references/media.md` | `yt-dlp` 기반 미디어 처리 |
| `skills/insane-search/references/twitter.md` | X/Twitter 접근 전략 |
| `skills/insane-search/references/naver.md` | 네이버 검색, 블로그, 금융 접근 전략 |
| `.codex-plugin/plugin.json` | Codex CLI 플러그인 매니페스트 |
| `.claude-plugin/plugin.json` | Claude Code 플러그인 매니페스트 |
| `.agents/plugins/marketplace.json` | Codex 로컬 마켓플레이스 메타데이터 |

## 설치 및 실행

### 프로젝트 한정 테스트

전역 설치 없이 이 저장소 안에서만 테스트하려면 프로젝트 루트에서 Codex를 실행한다.

```bash
codex --search
```

비대화형 테스트:

```bash
codex exec --search "현재 프로젝트의 로컬 insane-search 스킬을 사용해서 이 URL 접근 전략을 검토해줘: https://example.com"
```

### Codex CLI 스킬 직접 설치

가장 안정적인 방식은 스킬 폴더를 Codex 스킬 경로로 복사하는 것이다.

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
New-Item -ItemType Directory -Force (Join-Path $codexHome "skills") | Out-Null
Copy-Item -Recurse -Force ".\skills\insane-search" (Join-Path $codexHome "skills\insane-search")
```

복사 후 Codex CLI를 재시작한다. 최신 웹 검색이 필요한 요청은 `--search`를 켠다.

```bash
codex --search
codex exec --search "Use insane-search to retrieve this blocked URL: https://example.com"
```

### Codex 로컬 마켓플레이스

저장소 루트에 `.codex-plugin/plugin.json`과 `.agents/plugins/marketplace.json`이 있으므로 로컬 마켓플레이스로 등록할 수 있다.

```bash
codex marketplace add .
```

이 명령은 사용자 전역 Codex 설정을 변경할 수 있으므로 자동 검증이나 프로젝트 한정 테스트에서는 실행하지 않는 편이 안전하다.

### Claude Code 설치

```text
/plugin marketplace add https://github.com/fivetaku/gptaku_plugins.git
/plugin install insane-search
```

설치 후 Claude Code를 재시작한다.

## 동작 방식

`insane-search`는 요청을 받으면 먼저 검색인지 URL 읽기인지 판단하고, 대상 플랫폼에 맞는 레퍼런스를 선택한다. 이후 실패 신호에 따라 단계적으로 에스컬레이션한다.

| 단계 | 이름 | 시도 내용 | 다음 단계로 넘어가는 신호 |
| --- | --- | --- | --- |
| Phase 0 | 특수 엔드포인트 | X oEmbed, Reddit JSON, Hacker News API, arXiv API 등 | 인덱스에 없음, 응답 실패, 내용 부족 |
| Phase 1 | 경량 프로브 | 내장 웹 접근/검색, Jina Reader, curl UA, 모바일 URL, RSS, 캐시/아카이브 | 403/429, WAF 헤더, 빈 SPA, 챌린지 본문 |
| Phase 2 | TLS 임퍼소네이션 | `curl_cffi`로 Safari, Chrome, Firefox 타겟 시도 | TLS 우회 실패, JS 챌린지, 동적 렌더링 필요 |
| Phase 3 | 실제 브라우저 | Playwright MCP 렌더링, DOM 추출, 네트워크 요청 확인 | 로그인, 페이월, CAPTCHA, 권한 필요 |

본문 전체를 못 가져와도 OGP, JSON-LD, Schema.org 같은 메타데이터를 함께 확인한다. 이때 결과에는 원문 확인 여부와 사용한 접근 방식을 표시하는 것이 좋다.

## 사용 시나리오와 예시

### 1. 일반 URL 본문

```text
insane-search로 이 URL 본문 읽고 핵심만 요약해줘: https://example.com/article
```

기대 결과:

| 항목 | 예시 |
| --- | --- |
| 접근 방식 | Jina Reader, curl UA 변형, OGP/JSON-LD |
| 결과 | 제목, 작성일, 핵심 요약, 원문 링크 |
| 실패 시 | 403, 로그인 필요, 본문 없음, 메타데이터만 확인 |

### 2. X/Twitter 검색

```text
현재 프로젝트의 로컬 insane-search 스킬로 X에서 GPT 관련 최근 글 10개를 찾아서 작성자, 날짜, 요약, 링크를 표로 정리해줘
```

기대 결과:

| 열 | 설명 |
| --- | --- |
| 작성자 | 계정명 또는 표시 이름 |
| 날짜 | 확인 가능한 게시 시점 |
| 요약 | 검색 스니펫 또는 oEmbed 기반 요약 |
| 링크 | X/Twitter 원문 링크 |
| 확인 방식 | 웹 검색, oEmbed, syndication 등 |

### 3. Reddit 반응 요약

```text
insane-search로 Reddit에서 Codex CLI 관련 반응을 찾아서 긍정/부정/중립으로 나눠 요약해줘
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| 게시글 | 제목, 서브레딧, 점수, 댓글 수 |
| 댓글 분위기 | 긍정, 부정, 중립, 주요 논점 |
| 링크 | 게시글 URL |
| 접근 방식 | Reddit `.json`, 모바일 UA, 웹 검색 |

### 4. YouTube 영상 요약

```text
insane-search로 이 유튜브 영상 자막을 추출하고 핵심 타임라인과 10줄 요약을 만들어줘: URL
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| 메타데이터 | 제목, 채널, 업로드일, 설명 |
| 자막 | 수동 자막 또는 자동 자막 가능 여부 |
| 요약 | 10줄 요약, 핵심 타임라인 |
| 접근 방식 | `yt-dlp --dump-json`, 자막 추출 |

### 5. 네이버 검색/블로그/뉴스

```text
현재 프로젝트의 로컬 insane-search 스킬로 네이버에서 GPT 관련 최신 뉴스와 블로그 글을 나눠서 찾아줘
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| 뉴스 | 제목, 출처, 날짜, 링크 |
| 블로그 | 제목, 블로그명, 요약, 링크 |
| 본문 읽기 | 모바일 URL 변환 또는 Jina/curl 접근 |
| 주의 | 네이버 카페 등 권한 필요 콘텐츠는 실패 가능 |

### 6. 쿠팡과 쇼핑 사이트

```text
insane-search로 쿠팡에서 10만원 미만 기계식 키보드를 찾아서 가격순으로 정리해줘
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| 상품 정보 | 상품명, 가격, 평점, 링크 |
| 보조 정보 | 배송, 옵션, JSON-LD 상품 데이터 |
| 접근 방식 | curl UA, TLS 임퍼소네이션, JSON-LD |
| 주의 | 가격과 재고는 확인 시점 기준 |

### 7. 긴 글 플랫폼

```text
insane-search로 이 Medium 글을 읽고 핵심 주장과 근거를 정리해줘: URL
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| 본문 | 접근 가능한 공개 본문 또는 미리보기 |
| 요약 | 핵심 주장, 근거, 결론 |
| 메타데이터 | 제목, 작성자, 날짜, OGP/JSON-LD |
| 실패 시 | 로그인/구독 필요, 메타데이터만 확인 |

### 8. 개발자/연구 정보 검색

```text
insane-search로 arXiv에서 최근 7일간 LLM agent 관련 논문을 찾아서 제목, 저자, 요약, 링크를 정리해줘
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| 논문 | 제목, 저자, 초록 요약, arXiv 링크 |
| 패키지 | npm/PyPI 이름, 버전, 설명, 링크 |
| Q&A | Stack Overflow 질문, 답변 요약, 링크 |
| 접근 방식 | arXiv Atom, Registry API, Stack Exchange API |

### 9. RSS와 뉴스 모니터링

```text
insane-search로 이 사이트의 RSS나 feed 엔드포인트가 있는지 확인해줘: https://example.com
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| Feed 후보 | `/rss`, `/feed`, Atom, Google News RSS |
| 최신 글 | 제목, 날짜, 링크 |
| 파서 | `feedparser` |
| 실패 시 | RSS 없음, 웹 검색으로 대체 |

### 10. 캐시와 아카이브

```text
insane-search로 이 URL의 Wayback Machine 저장본이 있는지 확인해줘: https://example.com/page
```

기대 결과:

| 항목 | 설명 |
| --- | --- |
| 저장본 | Wayback 또는 archive.today 링크 |
| 기준 시점 | 아카이브 저장 날짜 |
| 결과 신뢰도 | 최신 원본이 아닐 수 있음 |
| 사용 시 표시 | “아카이브 기준”이라고 명시 |

### 11. 막힌 사이트 진단

```text
이 URL이 안 열리는데 insane-search로 접근 가능한 방법을 단계별로 시도하고 결과를 알려줘: URL
```

기대 결과:

| 열 | 설명 |
| --- | --- |
| Phase | Phase 0~3 |
| 방법 | 시도할 접근 방법 |
| 성공 가능성 | 높음, 중간, 낮음 |
| 실패 신호 | 403, WAF, 빈 SPA, 로그인 필요 |
| 다음 조치 | 다음 Phase 또는 인증 필요 보고 |

## 결과물 형식

사용자가 별도 형식을 지정하지 않으면 다음 형태가 가장 실용적이다.

### URL 요약 결과

| 필드 | 내용 |
| --- | --- |
| 제목 | 페이지 제목 |
| 출처 | 사이트명 또는 작성자 |
| 확인 방식 | Jina, curl, JSON-LD, Playwright 등 |
| 핵심 요약 | 3~7개 bullet |
| 원문 링크 | URL |
| 한계 | 본문 일부만 확인, 로그인 필요 등 |

### 검색 결과 목록

| 필드 | 내용 |
| --- | --- |
| 순번 | 결과 번호 |
| 제목 | 게시글/문서 제목 |
| 출처 | 플랫폼, 작성자, 커뮤니티 |
| 날짜 | 확인 가능한 날짜 |
| 요약 | 핵심 내용 |
| 링크 | 원문 URL |
| 확인 방식 | 검색 스니펫, API, oEmbed, JSON |

### 진단 보고서

| 필드 | 내용 |
| --- | --- |
| 요청 대상 | URL 또는 플랫폼 |
| 문제 신호 | 403, WAF, CAPTCHA, 빈 SPA 등 |
| 시도한 방법 | Phase별 접근 목록 |
| 성공한 방법 | 실제로 내용을 얻은 방법 |
| 산출물 | 본문, 메타데이터, 링크, 실패 사유 |
| 다음 조치 | 재시도, 브라우저 필요, 인증 필요 |

## LLM 통합 지침

LLM이나 에이전트가 `insane-search`를 사용할 때는 다음 순서를 따른다.

1. `skills/insane-search/SKILL.md`를 먼저 읽는다.
2. 요청이 일반 차단, 403, WAF, 빈 SPA라면 `references/fallback.md`를 읽는다.
3. 플랫폼이 명확하면 해당 레퍼런스만 추가로 읽는다.
4. URL 읽기와 키워드 검색을 구분한다.
5. 최신 검색이 필요하면 Codex CLI에서는 `--search`가 켜져 있는지 확인한다.
6. 본문 전체를 못 읽으면 OGP, JSON-LD, RSS, 아카이브를 보조 결과로 확인한다.
7. 로그인, CAPTCHA, 유료구독, 권한 필요 콘텐츠는 우회 대상으로 보지 말고 실패 사유로 보고한다.

플랫폼별 레퍼런스 선택:

| 요청 | 읽을 문서 |
| --- | --- |
| 일반 차단 URL | `fallback.md`, `jina.md`, `metadata.md` |
| X/Twitter | `twitter.md` |
| Reddit, HN, Wikipedia, npm, PyPI | `json-api.md` |
| Bluesky, Mastodon, Stack Overflow, arXiv, GitHub | `public-api.md` |
| YouTube, Vimeo, TikTok, Twitch | `media.md` |
| 네이버 | `naver.md` |
| RSS, 뉴스 모니터링 | `rss.md` |
| WAF/TLS 차단 | `tls-impersonate.md` |
| JS 렌더링/숨은 API | `playwright.md` |
| 캐시/아카이브 | `cache-archive.md` |

## 의존성 및 도구

| 도구 | 필요성 | 용도 |
| --- | --- | --- |
| Codex CLI | 선택 | Codex 스킬 또는 플러그인으로 사용 |
| Claude Code | 선택 | Claude 플러그인으로 사용 |
| Python/pip | 권장 | `curl_cffi`, `feedparser`, `yt-dlp` 설치 |
| `curl` | 권장 | 경량 HTTP 요청 |
| `yt-dlp` | 미디어 작업 시 필요 | 영상 메타데이터, 자막 |
| Node.js/npx | Playwright 사용 시 필요 | MCP 브라우저 자동화 |
| `gh` | GitHub 작업 시 선택 | GitHub API/검색 |

필요 시 설치되는 Python 패키지:

```bash
pip install curl_cffi
pip install feedparser
pip install yt-dlp
```

Playwright MCP:

```bash
codex mcp add playwright -- npx @playwright/mcp@latest
claude mcp add playwright -- npx @playwright/mcp@latest
```

## 한계와 주의사항

- 로그인 후에만 보이는 콘텐츠는 자동 접근 대상이 아니다.
- CAPTCHA나 사람 인증을 우회하는 목적의 자동화는 실패로 처리한다.
- 유료구독, 페이월, 지역 차단 콘텐츠는 메타데이터만 얻거나 실패할 수 있다.
- 일부 비공식 API는 플랫폼 변경으로 언제든 동작하지 않을 수 있다.
- 검색 스니펫, 아카이브, OGP 메타데이터는 원문 전체와 다를 수 있다.
- `codex marketplace add .`는 사용자 Codex 설정을 변경하므로 프로젝트 한정 테스트에서는 실행하지 않는다.

## 검증 체크리스트

| 항목 | 확인 방법 |
| --- | --- |
| 스킬 본문 존재 | `skills/insane-search/SKILL.md` 확인 |
| 레퍼런스 누락 없음 | `skills/insane-search/references/`에 12개 문서 존재 |
| Codex 매니페스트 | `.codex-plugin/plugin.json` JSON 파싱 |
| Claude 매니페스트 | `.claude-plugin/plugin.json` JSON 파싱 |
| Codex 마켓플레이스 | `.agents/plugins/marketplace.json`의 `source.path` 확인 |
| 스킬 직접 설치 | `$CODEX_HOME/skills/insane-search` 또는 `~/.codex/skills/insane-search` 복사 |
| 최신 검색 | `codex --search` 실행 여부 확인 |
| 브라우저 fallback | Playwright MCP 등록 여부 확인 |

## 프롬프트 예시 모음

```text
현재 프로젝트의 로컬 insane-search 스킬로 X에서 GPT 관련 최근 글 10개를 찾아서 작성자, 날짜, 요약, 링크를 표로 정리해줘
```

```text
insane-search로 Reddit에서 Codex CLI 관련 반응을 찾아서 긍정/부정/중립으로 나눠 요약해줘
```

```text
insane-search로 이 유튜브 영상 자막을 추출하고 핵심 타임라인과 10줄 요약을 만들어줘: URL
```

```text
현재 프로젝트의 로컬 insane-search 스킬로 네이버에서 GPT 관련 최신 뉴스와 블로그 글을 나눠서 찾아줘
```

```text
insane-search로 쿠팡에서 10만원 미만 기계식 키보드를 찾아서 가격순으로 정리해줘
```

```text
이 URL이 안 열리는데 insane-search로 접근 가능한 방법을 단계별로 시도하고 결과를 알려줘: URL
```
