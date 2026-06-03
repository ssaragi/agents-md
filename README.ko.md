<!-- markdownlint-disable MD033 MD041 -->
<div align="right">
  <a href="./README.md">English</a> | <strong>한국어</strong>
</div>

# agents-md

도구 중립(agent-agnostic) AI 에이전트 지침. `AGENTS.md` 하나로 Claude Code·Gemini CLI 등 여러 도구에 공통 규칙을 제공한다.

## 무엇인가

`AGENTS.md`는 Linux Foundation(AAIF) 산하의 오픈 표준으로, Claude Code·Codex·Cursor·Copilot·Gemini CLI·Aider·Windsurf·Zed 등이 native로 읽는다. 이 저장소는 그 정본(source of truth)을 버전 관리한다.

> 참고: 이 저장소는 **지침 파일**을 담는다. subagent 정의가 아니다. Claude Code 서브에이전트나 도구별 확장은 [`agent-extensions`](https://github.com/ssaragi/agent-extensions)에 둔다.

- **Passive context** (항상 적용): 보안 가드레일, 포맷 규칙, 상시 규약 → `AGENTS.md`
- 필요할 때만 로드하는 특정 워크플로우 → skill, [`skills`](https://github.com/ssaragi/skills) 참고
- 도구 고유 설정(MCP·hooks·권한) → [`agent-extensions`](https://github.com/ssaragi/agent-extensions)

## 구조

```text
agents-md/
├── AGENTS.md      # 정본 지침
├── README.md
└── README.ko.md
```

## 적용

```bash
# 사용자 전역
cp AGENTS.md ~/.agents/AGENTS.md

# 프로젝트 단위
cp AGENTS.md <project>/AGENTS.md
```

대부분의 최신 도구는 `AGENTS.md`를 직접 읽는다. 고유 파일명을 기대하는 도구는 별칭 링크로 연결한다.

```bash
ln -sf AGENTS.md CLAUDE.md     # Claude Code 구버전
ln -sf AGENTS.md GEMINI.md     # Gemini CLI (공통 규칙)
```

## 무엇을 어디에 두나

`AGENTS.md`에는 **모든 도구에 공통인 규칙만** 둔다. 도구 고유 오버라이드는 각자 파일로.

| 위치 | 용도 |
| --- | --- |
| `AGENTS.md` (이 저장소) | 공통 규약 — 모든 에이전트 |
| `CLAUDE.md` | Claude 고유 오버라이드 |
| `GEMINI.md` | Gemini 고유 오버라이드 |

## 관련 저장소

| 저장소 | 역할 |
| --- | --- |
| [skills](https://github.com/ssaragi/skills) | 순수 SKILL.md 스킬 (범용 + skills.sh) |
| [agent-extensions](https://github.com/ssaragi/agent-extensions) | 도구별 확장 (Claude / Gemini / Ollama) |
| [claude-marketplace](https://github.com/ssaragi/claude-marketplace) | Claude 마켓플레이스 카탈로그 |

## 라이선스

MIT — see [LICENSE](./LICENSE).
