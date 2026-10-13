# QUERY — 위키 기반 질문 답변

트리거: "어떻게 동작해?", "흐름 설명해줘", "~와 ~의 관계", "~에 대해 정리"

---

## 절차

1. **wiki-index 라우팅** — `docs/wiki/wiki-index.md`의 한 줄 요약으로 관련 페이지를 고르고 읽는다. 질문의 명사가 index에 없으면 `rg -l -i "<명사>" docs/wiki`로 보강한다.

2. **원본 확정** — 페이지의 related_files·sources를 `rg`로 열어 현재값을 확인한다. wiki 서술과 원본이 다르면 원본이 맞고, 차이는 DRIFT 대상으로 기록한다.

3. **인용 포함 답변** — 출처: 파일 경로 (+ 줄 번호)

4. **가치 있는 답변 → 위키에 환류 제안**:
   ```
   이 답변을 docs/wiki/synthesis/YYYY-MM-DD-주제.md로 저장할까요?
   ```

5. **wiki-log.md 기록**
