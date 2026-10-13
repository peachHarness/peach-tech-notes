# INGEST — Raw Source → 위키 추가

> 전량 스캔 + 사람 확인 경로. 자동 변경분 경량 처리는 `op-INCREMENTAL.md`를 쓴다.

트리거: "ingest", "wiki에 추가", "문서화해줘", 파일/모듈 언급

---

## 절차

1. **소스 파악** — `rg`로 후보를 좁히고 원본을 직접 Read한다:
   ```bash
   rg -l -i "모듈명 또는 키워드" api front docs   # 후보 파일
   git log --format='%h %s' --since=<마지막 wiki 갱신일> -- <모듈 경로>   # 변경 맥락
   ```

2. **요약 확인** — 핵심 3~5줄 요약 후 사람에게 확인

3. **wiki 페이지 생성/업데이트**:
   - code: 모듈 → `entities/module-이름.md`, API → `entities/api-이름.md`, DB → `entities/schema-이름.md`
   - para: 노트 → `sources/YYYY-MM-DD-제목.md`, 인물 → `entities/이름.md`, 프로젝트 → `entities/project-이름.md`
   - 대상 프로젝트에 `docs/기능별설명/`이 있으면 `wiki-경계규칙.md`를 읽고 wiki에 쓸 내용인지 feature-docs 영역인지 먼저 판단한다 (단일 기능 심층 내용은 wiki에 중복 서술하지 않고 링크만)

4. **concepts/ 업데이트** — 아키텍처 패턴, 도메인 개념 반영

5. **related_files 경로 검증** (code 모드):
   - related_files에 넣기 전 `ls` 또는 `Glob`으로 실제 존재 확인
   - 존재하지 않는 경로는 제외하거나 정확한 경로로 수정

6. **diagrams/ 생성** (필요 시) — Mermaid로 흐름 시각화

7. **wiki-index.md 갱신** + **wiki-log.md 기록**

## 페이지 형식

```yaml
---
tags: [wiki, entities|concepts|synthesis|sources|diagrams]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [소스 파일 경로]
related_files: [직접 연관된 파일] # code 모드
---

# 제목
> 한 줄 요약

## 핵심 내용
## 연결된 위키 페이지
- [[관련 페이지]]
## 원본 소스
- `경로/파일명`
```
