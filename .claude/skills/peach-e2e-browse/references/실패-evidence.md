# 실패 evidence (Failure Artifacts)

> suite/scenario 실행이 실패했을 때, 재실행 없이 원인을 분리하기 위한 최소 실패 evidence 계약.
> `peach-e2e-browse` 시나리오 모드(단위·suite)와 `node-team-e2e`가 공유한다.
> (저장 경로·코드 식별자는 `evidence`/`FAIL_EVIDENCE`를 그대로 쓴다. 영어 식별자는 인프라 구현과 일치시키기 위함이고, "실패 evidence"는 이를 가리키는 한글 표시 용어다.)

## 핵심 원칙

- **성공은 요약만**: 성공 Step/시나리오는 상세 evidence를 남기지 않는다. PASS 요약 한 줄이면 충분하다.
- **실패는 구조화 1회**: 실패 순간의 상태를 한 번 구조화해 남긴다. 전체 로그를 늘리는 게 아니라, 실패 순간만 좁혀 보존한다.
- **최초 실패 보존**: 자동수정으로 통과하더라도 최초 실패 evidence와 수정 이력은 남긴다.
- **재실행 불요**: 다른 세션/AI가 실패 evidence만 읽고 원인을 프론트/스토어/API/데이터전달/라우팅으로 분류할 수 있어야 한다.

## 수집 위치

실패 evidence 수집은 **e2e 실행 인프라**(`./e2e.sh`, `lib/connect.js`)가 담당한다. 단위 시나리오 `.js` 안에 수집 코드를 넣지 않는다.

이유:
- 시나리오 `.js`는 화면 조작·검증만 담당하고 DB/파일 I/O를 지지 않는다(DB-free 원칙). 수집 코드를 시나리오에 넣으면 이 경계가 무너지고 재활용성이 깨진다.
- console/network는 Playwright 이벤트를 **실행 시작 시점에 구독**해 두어야 실패 순간까지의 로그가 모인다. 실패 후 등록은 이미 늦다. 구독은 `connect.js`가 `page`를 반환할 때 한 번에 거는 것이 자연스럽다.

Playwright 내장 API만으로 대부분 수집된다(새 의존성 불필요):

| artifact | Playwright API |
|----------|----------------|
| screenshot.png | `page.screenshot({ path })` |
| dom.html | `page.content()` |
| 실패 URL | `page.url()` |
| console.json | `page.on('console')`, `page.on('pageerror')` (실행 시작 시 구독) |
| network.json | `page.on('response')` (실행 시작 시 구독) — 각 응답마다 `ts`(타임스탬프)·method·url·status·요청헤더·요청본문 기록. 응답 본문은 **4xx/5xx + JSON 응답(API)** 에 대해 보존(실패 직전 API가 무엇을 돌려줬는지가 단서). HTML/이미지 등 정적 리소스 본문은 노이즈·용량 때문에 제외. 최근 50건 유지 |
| error.txt | 러너 try/catch의 에러 객체 |
| state.json | `e2e/.tmp/*.json` 파일 사본 |

> **요청/응답 이력 상세도 원칙**: network.json은 *실패 원인 분석*에 필요한 만큼만 남긴다. 성공(2xx) JSON 응답 본문도 실패 직전 맥락이 되므로 함께 남기되, ① 모든 응답 헤더/본문은 마스킹 게이트를 거치고 ② 본문은 크기 캡(약 4KB)으로 잘라 평문 누적·용량 폭주를 막는다. **성공 시나리오는 evidence를 만들지 않는다**(성공=요약만 원칙 유지) — 즉 상세 이력은 "실패가 난 시나리오의 실패 순간"에만 남는다.

인프라가 아직 실패 evidence를 생성하지 못하는 환경이면, AI가 실패 직후 Playwright targetId page로 `page.content()`·screenshot·`location.href`·DOM 평가 결과를 직접 수집해 같은 파일 구성으로 남긴다.

## 저장 경로

```
e2e/.tmp/evidence/{suite명 또는 scenario명}-{YYMMDD-HHmmss}/   # 시나리오별 폴더
├── summary.md
├── error.txt
├── dom.html
├── console.json
├── network.json
├── state.json
└── screenshot.png
```

## 원인 분류표

실패 evidence를 종합해 `summary.md`에 원인 후보를 표시한다. 단정하지 말고 후보로 적는다.

| 관찰된 흔적 | 원인 후보 |
|------------|----------|
| selector timeout + DOM에 요소 없음 | 프론트 렌더링 / selector 문제 |
| selector timeout + network에 API 4xx/5xx 존재 | 화면 대기 실패는 **증상**, API 실패가 원인 후보 |
| console error / uncaught exception 존재 | 프론트 런타임 / store 오류 후보 |
| state.json 누락 또는 필요한 PK 없음 | suite 데이터 전달 문제 후보 |
| URL 불일치 (예상 경로와 다름) | 라우팅 / 권한 / 세션 문제 후보 |
| network.json 0건 | 실제 무요청이거나, **같은 CDP 포트의 다른 클라이언트가 Fetch 도메인을 점유**해 수집이 누락됐을 수 있음 (아래 주의 참조) |

핵심 판별: **화면 실패가 원인인지 증상인지**를 가린다. success toast timeout이 떴어도 network.json에 400이 있으면 화면은 증상이고 수정 위치는 payload/schema/API validation 쪽이다.

> **network.json 0건 해석 주의**: `connectOverCDP`로 attach한 탭에서, 같은 CDP 엔드포인트에 붙은 **다른 클라이언트가 request interception(CDP Fetch 도메인)을 점유**하면, 이 프로세스의 fetch가 `Fetch.requestPaused`로 멈춰 서버 도달·응답이 모두 차단된다(network.json이 빈 배열이 됨). 즉 0건이 "요청이 없었다"를 보장하지 않는다. 화면(selector) 검증은 영향이 없고 network 수집만 깨진다. network 증거가 중요한데 0건이면, 현재 CDP 포트(기본 9333)에 붙은 다른 CDP 클라이언트(브라우저 자동화 도구·확장·DevTools 등)를 종료한 뒤 재실행해 확인한다. 어떤 클라이언트가 점유했는지는 외부에서 단정하기 어려우므로 `summary.md`도 후보로만 안내한다.

## summary.md 템플릿

```markdown
# FAIL_EVIDENCE — {suite/scenario명} / {step명}

- 수집 시각: {YYYY-MM-DD HH:mm:ss}
- suite 파일: {경로}
- scenario 파일: {경로}
- 실패 Step: {step명}
- 실패 액션: {클릭/입력/대기/이동 등}
- 실패 URL: {location.href}

## 에러 (요약)
{error.txt 첫 줄~핵심 부분. 전문은 error.txt}

## 원인 후보
{분류표 기준 1~2개. 예: "API validation 400 — 화면 success toast timeout은 증상"}

## 근거
- DOM: {요소 유무 / 핵심 selector 평가 결과}
- console: {error 유무}
- network: {마지막 API method/path/status}
- state: {필요한 PK 유무}

## 자동수정 시도 이력
| 회차 | 추정 원인 | 적용한 수정 | 결과 |
|------|----------|------------|------|
```

## 민감정보 마스킹 (필수 게이트)

`network.json`(및 console에 섞인 토큰)에 자격증명이 평문으로 남으면 안 된다.

- `Authorization` 헤더 → `***`
- `password` / `token` / `secret` / `apiKey` 등 자격증명 필드 → `***`
- 쿠키 값 → `***`
- 토큰 발급 응답 본문 등 보조 호출 결과도 같은 기준으로 가린다.

마스킹을 보장할 수 없는 필드는 **저장하지 않는다.** 정보가 줄더라도 평문 노출보다 낫다.

> **마스킹은 키 이름 기반이라 한계가 있다.** 토큰이 `data`/`value`/`q` 같은 일반 키에 담기면 못 가린다. 그래서 ① 본문 크기 캡(약 4KB)으로 노출면을 줄이고 ② evidence 폴더는 `.gitignore`로 커밋에서 제외하며 ③ JSON이 아닌 본문은 전문 대신 길이만 남긴다. 평문 흔적은 진단용 로컬 파일로만 존재하고 저장소·원격에는 올라가지 않게 한다.

## 보존 / 정리

- 실패 evidence는 휘발성 `e2e/.tmp/evidence/` 아래에 시나리오별로 쌓인다. `e2e/.gitignore`의 `.tmp/`가 이를 자동으로 커밋에서 제외한다(스크린샷·페이로드 흔적 방지).
- suite run 초기화(`rm -f e2e/.tmp/e2e_*_state.json`)는 **state 파일만** 지운다. `evidence/`는 글로브에 걸리지 않아 보존된다 — 다음 실행이 직전 실패 evidence를 지우지 않는다.
- 오래된 `evidence/` 디렉터리는 주기적으로 정리한다.
- 실패 evidence는 진단용 흔적이며, E2E 검증 통과 근거가 아니다.
