# WIKI-AGENTS.md 템플릿

> INIT 시 이 템플릿을 기반으로 `docs/wiki/WIKI-AGENTS.md`를 생성한다.
> 프로젝트명, 모드를 치환하여 적용.
> 템플릿 버전: 0.3.0

---

```markdown
# WIKI-AGENTS — {프로젝트명} 위키 운영 규칙

> Karpathy LLM Wiki 패턴 기반. 세션 시작 시 이 파일을 먼저 읽는다.
> 템플릿 버전: 0.3.0

## 역할 분리

| 역할 | 책임 |
|------|------|
| 사람 | 소스 추가, 방향 설정, 질문, INGEST 요청 |
| LLM | `docs/wiki/` 파일 생성·업데이트, Raw Source는 읽기만 |

## 3계층 구조

| 계층 | 위치 |
|------|------|
| Raw Source (읽기 전용) | {raw_source_paths} |
| Wiki Layer (LLM 소유) | docs/wiki/ |
| Schema (협력 진화) | docs/wiki/WIKI-AGENTS.md |

## 검색

- 흐름·의도·과거 결정: `docs/wiki/wiki-index.md` 한 줄 요약 → 페이지 → related_files 로 원본 진입
- 심볼·경로·도메인 명사: `rg`
- wiki 경로·서술은 힌트다. 현재값은 항상 원본으로 확정한다

## 오퍼레이션

| 오퍼레이션 | 트리거 | 동작 |
|-----------|-------|------|
| INGEST | "wiki에 추가", 모듈/노트 언급 | 소스 → 위키 생성/업데이트 |
| INGEST-INCREMENTAL | 개발 스킬 완료 스텝, `.tmp/wiki-events/` 큐, 게이트 대상 경로 변경 완료 | 변경분만 자동 갱신 (사람 확인 없음, 주기 LINT 필수 짝) |
| QUERY | "어떻게 동작해?", "설명해줘" | 위키 기반 답변 |
| DRIFT | "wiki 업데이트" | git 변경 → 위키 갱신 ({drift_status}) |
| LINT | "wiki 점검", "lint" | 모순·고아·드리프트 탐지 |

## wiki 복리 게이트

아래 경로를 수정하는 작업은 완료 전에 wiki 갱신 여부를 판단한다.

- `.claude/skills/`, `hooks/`, `.claude/settings.json`, `.codex/`
- `AGENTS.md`, `CLAUDE.md`, `README.md`
- `docs/spec/`, `docs/계획/`, `docs/wiki/WIKI-AGENTS.md`
- 그 외 기능·구조에 의미 있는 코드 변경

필수 규칙:
- 반영할 내용이 있으면 관련 wiki 페이지와 `docs/wiki/wiki-log.md`를 갱신한다.
- 반영할 내용이 없으면 `docs/wiki/wiki-log.md`에 `SKIP` 사유를 남긴다.
- 완료 보고에 반드시 `wiki 갱신: 완료(페이지)` 또는 `wiki 갱신: 스킵(사유)`를 포함한다.

## 핵심 원칙

- Raw Source 절대 수정 금지
- `docs/wiki/` 하위에만 쓰기
- 검색은 wiki-index → rg. 별도 색인 도구를 두지 않는다
- 언어: 한국어 (기술 용어는 영어 유지)
```

---

## 치환 변수

| 변수 | code 모드 | 옵시디언 모드 |
|------|----------|----------|
| `{프로젝트명}` | 프로젝트 디렉토리명 | 옵시디언 |
| `{raw_source_paths}` | `api/`, `front/`, `docs/` 등 | `0-Inbox/`, `1-Project/`, `2-Area/`, `3-Resource/`, `4-Archive/` |
| `{drift_status}` | `.git 있음 — 활성` | `.git 없음 — 비활성` |
