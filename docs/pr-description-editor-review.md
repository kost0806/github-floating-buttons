# PR Description 에디터를 VS Code 엔진으로 교체하는 것에 대한 기술 검토

> 작성일: 2026-08-30 · 대상: `github-floating-buttons` (MV3 Chrome 확장)
> 상태: **검토 문서. 구현 코드는 포함하지 않음.**

## 0. 한 줄 결론

**기술적으로 가능하다** — GitHub 의 실제 CSP 환경에서 Monaco(= VS Code 에디터 엔진)를
띄우고 PR description textarea 와 양방향으로 묶는 것까지 실측으로 확인했다.
다만 **GitHub 기본 편집기를 통째로 대체하는 방식은 비용 대비 손실이 커서 권장하지 않는다.**
"버튼으로 여는 옵트인 편집기 오버레이" 형태가 이 확장의 성격과 리스크에 맞다.

---

## 1. 용어 정리: "vscode engine" 의 범위

| 후보 | 내용 | 확장에서 사용 가능? |
| --- | --- | --- |
| **Monaco Editor** | VS Code 의 에디터 위젯만 떼어낸 npm 패키지 (`monaco-editor`) | **가능** (본 문서의 검증 대상) |
| VS Code Web (vscode.dev / code-server) | 워크벤치 전체. 확장 호스트·파일시스템·서비스워커 필요 | 실질적으로 불가. 별도 오리진에서 iframe 으로 띄우는 형태만 가능하고, GitHub 의 `frame-src` 가 외부 오리진을 막는다 |
| CodeMirror 6 | VS Code 엔진은 아니지만 GitHub 자신이 웹 에디터에서 쓰는 엔진 | 가능. 아래 3안에서 비교 |

따라서 이 문서에서 "vscode engine 교체" = **Monaco 도입**으로 해석한다.

---

## 2. 실측 검증 (재현 가능)

### 2.1 방법

- `github.com` 이 실제로 내려주는 `Content-Security-Policy` 헤더를 그대로 복사해
  로컬 페이지에 붙이고(= CSP 복제본), 그 페이지에 `pull_request[body]` textarea 를 배치.
- 임시 MV3 확장(`content_scripts` + `web_accessible_resources`)을 Chromium 에 로드해
  content script 관점에서 필요한 기능들을 하나씩 프로브.
- Monaco `0.56.0` 의 `min/vs`(AMD 빌드) 사용.

검증 시점의 GitHub CSP 중 중요한 지시자:

```
default-src 'none'
script-src   github.githubassets.com
style-src    'unsafe-inline' github.githubassets.com
font-src     github.githubassets.com
worker-src   github.githubassets.com github.com/assets-cdn/worker/ ...
frame-src    viewscreen.githubusercontent.com notebooks.githubusercontent.com
```

### 2.2 결과

| 프로브 | 결과 | 의미 |
| --- | --- | --- |
| 페이지 컨텍스트에서 `blob:` Worker 생성 | ❌ 차단 (`worker-src` 위반) | **Monaco 기본 워커 전략이 GitHub 에서 동작하지 않음** |
| 페이지 컨텍스트에서 `chrome-extension://` Worker 생성 | ❌ 차단 (cross-origin worker, CSP 무관한 브라우저 규칙) | 워커 우회로 없음 |
| 페이지에 인라인 `<style>` 주입 | ✅ | `'unsafe-inline'` 덕분에 Monaco CSS 주입 정상 |
| 확장 리소스를 가리키는 `@font-face` | ✅ | `chrome-extension:` 리소스는 페이지 CSP 예외 |
| Monaco 내장 codicon (**data: URI 폰트**) | ❌ 차단 (`font-src` 에 `data:` 없음) | 아이콘이 두부(tofu)로 깨짐 → **우회 필요** |
| codicon `@font-face` 를 확장 URL 로 재선언 | ✅ 로드됨 | 위 문제의 해결책 확인 |
| 페이지에 `<script src="chrome-extension://...">` 주입 | ✅ | AMD 로더를 메인 월드에 올릴 수 있음 |
| **확장 iframe(`chrome-extension://...`) 임베드** | ✅ 로드됨 | `frame-src` 에 없어도 확장 리소스는 예외 |
| **iframe 안에서 Monaco 생성** | ✅ 376–555 ms | B안 성립 |
| **페이지 안(메인 월드)에서 Monaco 생성** | ✅ ~1.8 s (콜드) | A안 성립 |
| Monaco → textarea 동기화 (네이티브 setter + `input` 이벤트) | ✅ `textarea.value` 반영 확인 | React/Rails 폼 모두에 통하는 표준 기법 |
| 워커 차단 시 Monaco 동작 | ⚠️ 경고 후 **메인 스레드 폴백**으로 계속 동작 | 기능은 살지만 UI 프리징 위험 |

Monaco 가 GitHub CSP 하에서 실제로 렌더링되고 마크다운 하이라이팅까지 되는 것을
스크린샷으로 확인했다(인페이지 1개 + 확장 iframe 1개 동시).

### 2.3 번들 비용 (실측)

마크다운 편집 1개를 띄울 때 런타임에 실제로 로드되는 파일 합계:

| 항목 | 크기 |
| --- | --- |
| Monaco 런타임 로드분 (`editor-*.js` 2.3MB, `toggleHighContrast-*.js` 1.2MB, `editor.main.css` 342KB 등 18개 파일) | **4.4 MB** (gzip 약 1.1 MB) |
| `monaco-editor/min/vs` 전체 (그대로 동봉 시) | **24 MB** |
| 참고: CodeMirror 6 + markdown + vim 단일 번들 | **734 KB** (gzip 246 KB) |

현재 확장 저장소 전체가 1,900 라인 남짓임을 감안하면, Monaco 도입은
**저장소 크기를 3~4 자릿수 배로 키우는 결정**이다.

---

## 3. 아키텍처 옵션 3안

### A안 — 페이지 안에 Monaco 직접 삽입 (메인 월드)

content script 가 `<script src="chrome-extension://…/vs/loader.js">` 를 페이지에 주입하고,
GitHub 의 textarea 를 숨긴 뒤 그 자리에 Monaco 를 붙인다.

- 장점: GitHub 레이아웃과 자연스럽게 어울림. 빌드 툴 불필요(AMD 빌드 그대로 사용).
- 단점:
  - 워커 불가 → **메인 스레드 폴백**. 긴 description 에서 입력 지연 가능.
  - codicon 폰트 **재선언 필수**(2.2 참고).
  - AMD 로더가 페이지 전역에 `window.define` / `window.require` 를 남긴다.
    GitHub 스크립트가 UMD 감지를 하면 오작동할 수 있어, 로드 직후 전역 정리(delete) 필요.
  - 우리 코드가 페이지 메인 월드에서 실행 → 격리(isolated world) 이점을 잃음.

### B안 — 확장 iframe 안에 Monaco (권장 구조)

`chrome-extension://…/editor.html` iframe 을 오버레이/사이드패널로 띄우고,
`postMessage` 로 본문을 주고받는다. iframe 임베드가 GitHub `frame-src` 를 뚫는 것을 실측 확인.

- 장점: 페이지 CSP·전역 오염에서 완전히 자유. 확장 자체 CSP만 적용. 로드 376ms 로 가장 빠름.
- 단점: GitHub 폼 안에 "끼워 넣는" 느낌은 안 남 → **오버레이/패널 UX 전제**.
  포커스·키보드 단축키·리사이즈를 직접 관리해야 함.
  (참고: iframe 내부 워커도 이번 테스트에선 실패했다 — Monaco 워커 청크 `importScripts` 가
  MV3 컨텍스트에서 막힘. 워커 경로를 확장 리소스로 정확히 지정하는 추가 작업이 필요하고,
  안 되면 A안과 동일하게 메인 스레드 폴백.)

### C안 — CodeMirror 6 (VS Code 엔진은 아님)

- 장점: **워커 불필요**(구조적으로 CSP 이슈 없음), 734KB, contenteditable 기반이라
  브라우저 맞춤법 검사·IME 궁합이 Monaco 보다 낫다. vim 키맵 플러그인 존재.
  GitHub 자신도 웹 에디터에 CodeMirror 6 를 쓴다.
- 단점: 번들러(esbuild 등) 필요 → 저장소의 "빌드 툴 없음" 원칙과 충돌.
  "VS Code 엔진"이라는 요구사항과는 다름.

### 비교 요약

| | A: 인페이지 Monaco | B: iframe Monaco | C: CodeMirror 6 |
| --- | --- | --- | --- |
| VS Code 엔진 | ✅ | ✅ | ❌ |
| 동봉 크기 | 4.4–24 MB | 4.4–24 MB | 0.7 MB |
| 초기화(실측) | ~1.8 s | ~0.4 s | 수십 ms 예상 |
| 워커 | 불가(폴백) | 추가 작업 필요 | 불필요 |
| 빌드 툴 | 불필요 | 불필요 | 필요 |
| GitHub 폼에 인라인 | ✅ | ❌(오버레이) | ✅ |
| 페이지 전역 오염 | 있음 | 없음 | 없음 |

---

## 4. 진짜 비용은 CSP 가 아니라 "GitHub 편집기 기능 상실"

textarea 를 Monaco 로 대체하면 GitHub 이 그 textarea 에 붙여 둔 기능들이 함께 사라진다.
CSP 보다 이쪽이 훨씬 큰 리스크다.

- `@` 멘션 / `#` 이슈·PR 참조 / `:` 이모지 자동완성 (`text-expander`)
- 이미지·파일 **붙여넣기/드래그 업로드** (`file-attachment`) — 업로드 토큰 처리 포함
- 마크다운 툴바, Saved replies, 슬래시 커맨드
- Preview 탭, 초안 자동 저장/복구
- `Ctrl/Cmd+Enter` 제출 등 GitHub 단축키
- 브라우저 맞춤법 검사 (Monaco 는 히든 textarea 구조라 사실상 불가)
- 한국어 IME 조합 — 산문 입력에서 Monaco 는 코드 편집만큼 검증되어 있지 않음
- 접근성(스크린리더) 동작이 GitHub 기본 폼과 달라짐

또한 GitHub 은 PR 본문 편집 UI 를 Rails 폼과 React(Primer `MarkdownEditor`) 두 갈래로
운영 중이고 계속 바뀐다. `SELECTORS` 유지보수 부담이 지금(리뷰/머지 버튼) 대비 크게 늘어난다.
GHES 는 버전별로 또 다르다.

> 참고: 본문 동기화 자체는 이미 이 확장이 쓰는 기법(`value` 설정 + `input` 이벤트 디스패치,
> `src/content/content.js` 의 자동 approve 코멘트 입력)과 동일하며, 실측에서도 정상 동작했다.
> React 제어 컴포넌트 대응을 위해 네이티브 setter 를 거쳐야 한다는 점만 추가된다.

---

## 5. 권장안

**"전면 교체"가 아니라 "옵트인 편집기"** 로 가는 것을 권한다.

1. **1단계 (권장 시작점)** — 플로팅 버튼에 `PR 본문 에디터 열기` 추가.
   버튼을 누르면 B안(확장 iframe) 오버레이가 열리고, 현재 description 을 불러와 편집한 뒤
   `저장` 시 원래 textarea 에 되쓴다. 평소에는 GitHub 기본 편집기가 그대로 살아 있으므로
   4장의 기능 상실이 발생하지 않는다. 이 확장의 정체성(플로팅 버튼)과도 일치한다.
2. **2단계 (선택)** — 옵션 페이지에 "PR 본문 편집 시 항상 에디터로 열기" 토글.
   기본값 off. 켜면 A안처럼 인라인 대체.
3. **엔진 선택** — "VS Code 그 느낌"이 목적이면 Monaco(B안).
   "가볍고 안정적인 편집기"가 목적이면 CodeMirror 6 가 객관적으로 유리하다.
   1단계 구조를 잡아두면 엔진은 나중에 갈아끼울 수 있다.

### 1단계 구현 시 필수 체크리스트

- [ ] Monaco 를 마크다운 전용으로 프루닝해 동봉 (불필요한 `vs/language/*`, `vs/assets/*.worker` 제거)
- [ ] `MonacoEnvironment.getWorkerUrl` 지정 + 실패 시 메인 스레드 폴백 허용
- [ ] codicon `@font-face` 를 `chrome-extension://` URL 로 재선언
- [ ] 오버레이 열림/닫힘, ESC, 포커스 트랩, 다크모드(GitHub `data-color-mode`) 동기화
- [ ] 저장 시 네이티브 setter + `input` 이벤트로 textarea 동기화 (React 대응)
- [ ] Chrome 웹스토어 재심사: 패키지 크기 급증·서드파티 라이브러리 동봉에 대한 설명 준비
- [ ] `_locales` 문자열 추가(en/ko)

---

## 6. 미확인 항목 (로그인 필요)

- 로그인 상태의 PR 본문 편집 DOM 실제 구조 (Rails 폼 vs React `MarkdownEditor` 분기,
  정확한 셀렉터·이벤트) — 셀렉터 후보군은 실제 계정에서 확인 후 `SELECTORS` 에 추가해야 한다.
- textarea 를 가린 상태에서 이미지 붙여넣기 업로드가 부분적으로라도 살아 있는지
  (`file-attachment` 가 조상 요소라 paste 가 버블링될 여지가 있음).
- GHES 각 버전의 CSP·DOM 차이.

## 부록 A. 검증 재현 방법

1. `curl -sSD- -o /dev/null https://github.com/<any>` 로 `Content-Security-Policy` 헤더를 뜬다.
2. 그 헤더를 그대로 붙여 응답하는 로컬 HTTP 서버를 띄운다(페이지에 `pull_request[body]` textarea 포함).
3. `manifest_version: 3` 임시 확장을 만들어 해당 로컬 오리진에 content script 를 매칭시키고,
   `web_accessible_resources` 에 `vs/*`, `editor.html`, `inpage.js` 를 등록한다.
4. content script 에서 (a) blob 워커, (b) 확장 폰트, (c) 확장 `<script>` 주입,
   (d) 확장 iframe, (e) 메인 월드 Monaco 생성 + textarea 동기화를 각각 프로브하고 콘솔 로그를 수집한다.
5. Playwright(Chromium)로 `--load-extension=<ext>` 로 띄워 콘솔 로그와 스크린샷을 수집한다.

검증에 쓴 임시 확장은 저장소에 포함하지 않았다(일회성 프로브).
