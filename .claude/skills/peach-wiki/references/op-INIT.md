# INIT — 최초 설정

> `docs/wiki/WIKI-AGENTS.md`가 없을 때 실행. INIT preflight·신규 생성 흐름의 SoT.
> 기본 경로는 항상 `docs/wiki/`이며, `.wiki/`와 `5-Wiki/`는 레거시 호환 마이그레이션 대상으로만 취급한다.

---

## 1. Preflight (2단계)

### Step 1: 모드 감지

```bash
ls -d .obsidian 2>/dev/null && echo "OBSIDIAN=true" || echo "OBSIDIAN=false"
ls -d .git 2>/dev/null && echo "GIT=true" || echo "GIT=false"
```

| .obsidian | .git | 모드 | DRIFT |
|-----------|------|------|-------|
| true | false | 옵시디언 | 비활성 |
| false | true | code | 활성 |
| true | true | code | 활성 |
| false | false | 일반 | 비활성 |

### Step 2: 기존 wiki 감지

```bash
ls -d docs/wiki 2>/dev/null && echo "docs/wiki/ 이미 존재 → INIT 불필요"
ls -d .wiki 2>/dev/null && echo ".wiki/ 발견 → 마이그레이션 필요"
ls -d 5-Wiki 2>/dev/null && echo "5-Wiki/ 발견 → 마이그레이션 필요"
```

- `docs/wiki/WIKI-AGENTS.md` 존재 → INIT 중단 ("이미 초기화됨" 안내)
- `.wiki/` 또는 `5-Wiki/` 발견 → 레거시 호환이 필요한 경우에만 §2 마이그레이션
- 아무것도 없음 → §3 신규 생성

---

## 2. 레거시 마이그레이션

과거 POC 구조를 흡수해야 할 때만 쓴다. 기본 흐름은 신규 생성 또는 기존 `docs/wiki/` 재사용이다.

### .wiki/ → docs/wiki/
```bash
mkdir -p docs/wiki
cp -r .wiki/* docs/wiki/
mv .wiki .wiki.bak
# WIKI-AGENTS.md 내 .wiki/ → docs/wiki/ 경로 치환
```

### 5-Wiki/ → docs/wiki/
```bash
mkdir -p docs/wiki
cp -r 5-Wiki/* docs/wiki/
mv 5-Wiki 5-Wiki.bak
```

마이그레이션 실패 시: 복사 실패면 `.bak` 생성 전이므로 원본 보존 → 사용자에게 수동 이동 안내.

---

## 3. 신규 생성

```bash
mkdir -p docs/wiki/{concepts,entities,synthesis,sources,diagrams}
```

→ `WIKI-AGENTS-템플릿.md` 기반 WIKI-AGENTS.md 생성
→ wiki-index.md 초기화
→ wiki-log.md 초기화
→ entities/project-overview.md 생성 (프로젝트 구조 파악 후)

---

## 4. AGENTS.md에 wiki 규칙 추가

대상 프로젝트의 AGENTS.md에 아래 섹션을 추가한다. **AGENTS.md가 없으면 이 규칙만으로 새 파일을 만들지 않는다** — 이미 존재하는 AGENTS.md에만 추가한다.

> 섹션 소유권·충돌 방지는 `wiki-경계규칙.md`의 "AGENTS.md 섹션 소유권" 표를 따른다.

```markdown
## wiki 참조 (필수)
코드 생성·분석 전 아래 순서를 따른다.
1. 흐름·의도·과거 결정은 `docs/wiki/wiki-index.md`의 한 줄 요약으로 페이지를 고르고, 그 페이지의 related_files로 원본에 들어간다
2. 심볼·경로·도메인 명사는 `rg`로 정의·호출부를 확정한다 (wiki 경로는 힌트일 뿐, 현재값은 원본으로 확정)
3. `docs/wiki/`가 없으면 기존 방식대로 진행

## wiki 복리 게이트 (필수)
아래 경로를 수정하는 작업은 완료 전에 wiki 갱신 여부를 판단한다.

- `.claude/skills/`, `hooks/`, `.claude/settings.json`, `.codex/`
- `AGENTS.md`, `CLAUDE.md`, `README.md`
- `docs/spec/`, `docs/계획/`, `docs/wiki/WIKI-AGENTS.md`
- 그 외 기능·구조에 의미 있는 코드 변경

필수 규칙:
- 반영할 내용이 있으면 `docs/wiki/` 관련 페이지와 `docs/wiki/wiki-log.md`를 갱신한다.
- 반영할 내용이 없으면 `docs/wiki/wiki-log.md`에 `SKIP` 사유를 남긴다.
- 완료 보고에 반드시 `wiki 갱신: 완료(페이지)` 또는 `wiki 갱신: 스킵(사유)`를 포함한다.
```

> 조회 규칙만 설치하면 갱신 압력이 없어 복리 루프가 축적 없이 끊긴다 (실측: 조회 규칙만 있던 프로젝트에서 22일간 코드 30커밋 동안 wiki 갱신 0건).
> 게이트 집행 주체는 **스킬 완료 스텝 + AGENTS.md 규칙**이다. hook 기반 게이트(commit 전 wiki-log 누락 감지)는 **선택 설치**이며 기본 절차에 포함하지 않는다 (2026-07-07 결정: 스킬 베이스 우선, hook은 2단계 보류). hook에서 인제스트를 직접 실행하지 않는다 (느림·개발 흐름 차단 위험).
> **중복 방지**: 대상 AGENTS.md에 이미 wiki 복리 루프/갱신 원칙 섹션이 있으면 게이트를 별도 섹션으로 만들지 않는다. 기존 섹션에 게이트 고유 내용(대상 경로 + SKIP 기록 + `wiki 갱신: 완료/스킵` 보고 의무)만 "완료 게이트" 소절로 병합한다.

---

## 5. 첫 ingest 영역 확인 + 완료

사람에게 첫 ingest 영역을 확인한다. 완료 확인:

```bash
ls docs/wiki/WIKI-AGENTS.md && echo "INIT 성공"
ls docs/wiki/wiki-index.md && echo "wiki-index 존재"
ls docs/wiki/wiki-log.md && echo "wiki-log 존재"
```

wiki-log.md에 기록:
```
## [YYYY-MM-DD] init | {프로젝트명}
- 모드: {code|para|일반}
- 마이그레이션: {.wiki/|5-Wiki/|없음}
```
