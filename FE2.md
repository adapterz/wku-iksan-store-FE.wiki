# 1) FE, BE 서버 포트 충돌 해결

## 결론
- 프론트엔드·백엔드 서버가 동일 포트(3000)를 사용해 발생한 충돌 문제를 프론트엔드 포트 변경(8080)과 Proxy 설정으로 해결

## 1. 작업 내용
- 프론트엔드·백엔드 서버 포트 충돌 문제 해결
- 로컬 개발 환경에서 프론트엔드 → 백엔드 API 요청을 위한 Proxy 설정 추가

## 2. 마주한 문제
- 프론트엔드 서버와 백엔드 서버가 동일한 포트(3000)를 사용하여 `EADDRINUSE` 에러 발생
- 로컬 환경에서 프론트엔드가 백엔드 API로 직접 요청 시 CORS 문제 발생 가능성 존재

## 3. 상세 작업 및 문제 해결 과정

### 3-1) 포트 충돌 해결
- `app.js`에서 프론트엔드 기본 구동 포트를 3000 → 8080으로 변경

  ```
  // 변경 전
  const PORT = process.env.PORT || 3000;

  // 변경 후
  const PORT = process.env.PORT || 8080;
  ```

### 3-2) Proxy 설정 추가
- `http-proxy-middleware`를 사용해 백엔드 포트(3000)로 요청을 포워딩하도록 설정
- `pathFilter: '/api'` 옵션을 적용하여 `/api` 경로만 백엔드로 라우팅되도록 구성
- `/api`가 포함되지 않은 정적 파일 요청·페이지 이동 요청은 프록시하지 않고 프론트엔드 서버가 직접 처리하도록 필터링

  ```
  const { createProxyMiddleware } = require('http-proxy-middleware');

  // 백엔드 API 서버로 요청 전달 (Proxy)
  app.use(
    createProxyMiddleware({
      pathFilter: '/api',
      target: 'http://localhost:3000',
      changeOrigin: true,
    })
  );
  ```

## 4. 결과
- 포트 충돌(`EADDRINUSE`) 및 CORS 문제 없이 프론트엔드·백엔드 서버 동시 구동 가능
- `/api` 경로 요청만 백엔드로 라우팅되어 정적 파일·페이지 요청과 API 요청이 명확히 분리됨

---

# 2) component.js 공통 서브페이지 헤더, 하단 네비게이션 바, 전체화면 검색 모달 생성 및 삽입 로직 구현

## 결론
- `component.js`에 서브페이지 공통 헤더, 하단 네비게이션 바, 전체화면 검색 모달을 함수화하여 동적 생성·삽입하는 구조를 구현
- 검색 모달은 조기 삽입 및 이벤트 위임(Event Delegation) 방식을 적용해 다른 페이지 스크립트와의 타이밍 문제를 해결

## 1. 작업 내용
- `component.js`에 서브페이지 공통 헤더(`getSubHeaderHTML`) 생성 및 동적 삽입 로직 구현
- `component.js`에 공통 하단 네비게이션 바(`getBottomNavHTML`) 생성 및 렌더링 로직 구현
- `component.js`에 전체화면 검색 모달(`getSearchOverlayHTML`) 공통 함수 작성 및 조기 삽입 처리

## 2. 상세 작업 및 문제 해결 과정

### 2-1) 공통 서브헤더 삽입
- `getSubHeaderHTML()` 함수 추가: 뒤로가기 버튼, 검색, 홈, 선물함 아이콘 그룹이 포함된 공통 헤더 HTML 반환
- `DOMContentLoaded` 시점에 메인 페이지(`index.html`)·마이페이지(`mypage.html`)를 제외한 서브페이지에서 `header.main-header` 영역 내부에 동적 삽입
  ```
  if (currentFile !== 'index.html' && currentFile !== 'mypage.html') {
          const headerElement = document.querySelector('header.main-header');
  ...
  }
  ```

- 동적으로 삽입된 뒤로가기 버튼(`id="btn-back"`)에 이전 페이지 이동 이벤트 리스너 재바인딩
  ```
  // 뒤로가기 버튼 이벤트 바인딩
  const btnBack = document.getElementById('btn-back');
  if (btnBack) {
      btnBack.addEventListener('click', (e) => {
          e.preventDefault();
          if (window.history.length > 1) {
              window.history.back();
          } else {
              window.location.href = 'index.html';
          }
      });
  }
  ```

### 2-2) 공통 하단 네비게이션 렌더링
- `getBottomNavHTML()` 함수 추가: 하단 네비게이션 바 HTML 구조 반환
- `DOMContentLoaded` 시점에 `nav.bottom-nav:not(.product-bottom-nav)` 요소를 찾아 내부 HTML을 해당 함수 결과값으로 덮어쓰기 (예외 페이지 제외 로직 적용)
  ```
  function getBottomNavHTML() {
      const isPresumedLoggedIn = localStorage.getItem('isLoggedIn') === 'true';
      const userIconClass = isPresumedLoggedIn ? "fa-solid fa-user logged-in" : "fa-regular fa-user";
      const dotHidden = isPresumedLoggedIn ? "" : "hidden";
      const textStr = isPresumedLoggedIn ? "my" : "login";
      const myHref = isPresumedLoggedIn ? "mypage.html" : "login.html";
 
      return ` ... `
  }
  ```

### 2-3) 검색 모달 공통화 및 이벤트 위임 처리
- `getSearchOverlayHTML()` 함수 추가: 검색 모달(닫기 버튼, 검색창, 최근 검색어 영역) HTML 반환
- `component.js` 파싱 시 `<body>` 하단에 모달을 즉시 삽입(`insertAdjacentHTML`)하여, 다른 페이지 스크립트(`home.js`, `mypage.js` 등)의 `DOMContentLoaded` 이벤트 실행 전 DOM을 우선 확보하도록 처리

```
// 검색 모달 동적 삽입 (가장 먼저 실행되어야 DOMContentLoaded에서 다른 스크립트들이 찾을 수 있음)
if (document.body && !document.getElementById('search-overlay')) {
    document.body.insertAdjacentHTML('beforeend', getSearchOverlayHTML());
}
```

- 동적 삽입 타이밍 문제 해결을 위해 전역 이벤트 위임(Event Delegation) 방식 적용
  - `btn-search-open`: 동적 삽입되므로 `document` 레벨에서 버블링을 이용해 클릭 감지
  - `btn-search-close`: 정적 삽입되므로 직접 바인딩

  ```
  // 동적 삽입 이후에 바인딩하기 위해 문서 전체에 위임(이벤트 버블링) 사용
  document.addEventListener('click', (e) => {
      const openBtn = e.target.closest('#btn-search-open');
        if (openBtn) {
          e.preventDefault();
          searchOverlay.classList.add('open');
          const searchInput = searchOverlay.querySelector('.search-overlay-input');
          if (searchInput) {
              setTimeout(() => searchInput.focus(), 50);
          }
      }
  });
  ```

  ```
  // btn-search-close는 정적 삽입(component.js 최상단)되어 있으므로 바로 바인딩 가능
  const searchCloseBtn = document.getElementById('btn-search-close');
  if (searchCloseBtn) {
      searchCloseBtn.addEventListener('click', () => {
          searchOverlay.classList.remove('open');
          updateActiveStates(); // 검색 오버레이 닫기 시 active 상태 복구
      });
  }
  ```

## 3. 결과
- 서브헤더·하단 네비게이션 바·검색 모달을 함수 단위로 공통화하여 여러 페이지에서 재사용 가능한 구조 확보
- 검색 모달의 조기 삽입 및 이벤트 위임 처리로 동적 DOM 요소에 대한 이벤트 바인딩 누락 문제 방지

---

# 3) 커스텀 이벤트(header:ready) 구독 구조 전환을 통한 이벤트 바인딩 오류 해결

## 결론
- `complete.html`, `giftbox.html` 진입 시 `component.js`의 동적 DOM 주입 시점과 페이지 스크립트 실행 시점이 어긋나며 `.nav-item` 클릭 이벤트 바인딩이 누락되는 문제 발생
- `DOMContentLoaded` 기반 이벤트 등록을 커스텀 이벤트(`header:ready`) 구독 구조로 전환하여 타이밍 경쟁을 근본적으로 제거

## 1. 마주한 문제
- `complete.html` 및 `giftbox.html` 진입 시 `component.js`의 동적 DOM 주입보다 페이지 스크립트가 먼저 실행되어 클릭 이벤트 바인딩 누락
- `.nav-item` 이벤트 등록 로직이 리스너 외부(전역 스코프)에 위치해 아직 생성되지 않은 DOM 요소를 참조함에 따라 발생한 타이밍 오류

## 2. 원인 분석
- 헤더·네비게이션 HTML은 `component.js`에서 비동기적으로 주입됨
- 반면 `complete.js`, `giftbox.js`는 `DOMContentLoaded` 시점에 곧바로 `.nav-item` 요소를 참조하려 시도
- 두 스크립트의 실행 순서가 보장되지 않아 DOM 주입 완료 전에 이벤트 바인딩 코드가 먼저 실행되는 타이밍 경쟁(race condition) 발생

## 3. 해결 방향
- 타이밍을 맞추는 방식이 아닌, 타이밍 경쟁 자체를 없애는 방식으로 해결
- DOM 주입 완료 신호를 커스텀 이벤트로 명시적으로 전달하고, 페이지 스크립트는 해당 신호를 구독하는 구조로 전환

## 4. 상세 작업 내용

### 4-1) 커스텀 이벤트 Dispatch (`component.js`)
- 헤더와 네비게이션 HTML 주입이 완전히 끝난 직후 `header:ready` 커스텀 이벤트를 명시적으로 발생시켜 완료를 알림
  ```
  document.dispatchEvent(new Event('header:ready'));
  ```

### 4-2) 커스텀 이벤트 Subscribe (`complete.js`, `giftbox.js`)
- 기존 `DOMContentLoaded` 리스너 대신 `header:ready` 커스텀 이벤트를 구독하도록 변경
- 파일 하단에 전역으로 분리되어 파싱 시점에 즉시 실행되던 하단 네비게이션 바(`.nav-item`) 이벤트 바인딩 로직을 `header:ready` 콜백 내부로 모두 이동
- 이를 통해 동적으로 주입된 네비게이션 요소도 안전하게 참조 가능하도록 보장
  ```javascript
  document.addEventListener("header:ready", async () => { ... }
  ```

## 5. 결과
- `component.js`의 DOM 주입 완료와 페이지 스크립트의 이벤트 바인딩 실행 순서가 명시적으로 보장됨
- `complete.html`, `giftbox.html` 진입 시 `.nav-item` 클릭 이벤트 누락 현상 해결

---

# 4) 하단 네비게이션 로그인 상태 연동 작업

## 결론
- 상단 네비게이션에 있던 유저 로그인 상태 아이콘·기능을 전역 범위의 하단 네비게이션(MY 탭)으로 이관
- `component.js`에 전역 인증 상태 점검 로직을 신설하여 모든 페이지에서 로그인 상태에 따른 동적 UI가 일관되게 동작하도록 개선

# 하단 네비게이션 로그인 상태 연동 작업

## 1. 작업 내용
- 상단 네비게이션 바의 유저 로그인 상태 아이콘 및 기능을 전역 범위의 하단 네비게이션(MY 탭)으로 이관
- `index.html` 우측 상단의 기존 상태 아이콘 버튼(`#btn-login-status`) 및 팝업/드롭다운 UI(`#login-status-dropdown`) 제거
- `component.js`에 전역 인증 상태 점검 로직(`checkGlobalAuthStatus`) 신설
- `home.js`의 기존 팝업 드롭다운 이벤트·로그아웃 로직을 제거하고, 커스텀 이벤트(`auth:updated`) 구독 구조로 전환

## 2. 마주한 문제
- 로그인 상태 UI가 `index.html` 상단에만 존재해, 네비게이션 바가 있는 다른 서브 페이지(`giftbox.html`, `complete.html` 등)에서는 로그인 상태가 반영되지 않음
- 페이지별로 인증 체크 로직을 각각 구현할 경우 코드 중복 및 유지보수 부담 발생
- 상단 UI의 팝업/드롭다운 구조로 인해 코드가 불필요하게 복잡해지고, 하단 네비게이션과 로그인 상태 UI가 분리되어 있어 사용자 경험이 일관되지 않음

## 3. 상세 작업 및 문제 해결 과정

### 3-1) 불필요해진 기존 상단 UI 제거 (`index.html`)
- `index.html` 우측 상단에 표시되던 기존 상태 아이콘 버튼(`#btn-login-status`) 제거
- 해당 버튼 클릭 시 노출되던 팝업/드롭다운 UI 전체(`#login-status-dropdown`) 및 로그아웃 버튼 제거로 코드 경량화 및 UI 단순화

### 3-2) 글로벌 인증 연동 및 UI 제어 (`component.js`)
- 하단 네비게이션 생성 로직(`getBottomNavHTML`) 내부의 MY 탭에 조작 가능한 ID 부여
- **[핵심]** `component.js`에 전역 인증 상태 점검 로직(`checkGlobalAuthStatus`) 신설
  - `index.html`뿐만 아니라 네비게이션 바가 존재하는 모든 서브 페이지(`giftbox.html`, `complete.html` 등)에서 서버(`/api/auth/me`)를 통해 유저 인증을 자동으로 체크
- **[동적 UI 변경]**
  - 로그아웃 상태: MY 탭 아이콘이 회색 속이 빈 사람 모양(`fa-regular fa-user`)으로, 텍스트가 `login`으로 변경되며 클릭 시 `login.html`로 이동
  - 로그인 상태: 아이콘이 초록색으로 채워진 사람 모양(`fa-solid fa-user` & `.logged-in`)으로 변경되고 상단에 초록 점(Dot) 표출, 텍스트가 `my`로 변경되며 클릭 시 `mypage.html`로 직행

### 3-3) 기존 로직의 의존성 제거 및 최적화 (`home.js`)
- 기존 메인 페이지(`home.js`)에 존재하던 팝업 드롭다운 클릭 이벤트, 로그아웃 호출 로직 등 잉여 코드 전면 삭제
- 메인 페이지 맞춤 추천 문구("OOO님을 위한 추천 상품") 기능 유지를 위해, `component.js`에서 발생시키는 커스텀 이벤트(`auth:updated`)를 구독하여 반응성 있게 동작하도록 최적화

## 4. 참고 및 검토 사항
- 로그인 상태 UI·기능이 하단 네비게이션(MY 탭)으로 일원화되어 모든 페이지에서 일관된 사용자 경험 제공
- 전역 인증 상태 점검 로직 신설로 서브 페이지별 중복 구현 없이 인증 상태 자동 반영
- 잉여 코드 제거 및 커스텀 이벤트 구독 구조 적용으로 코드 경량화 및 반응성 확보

## 5. 배운 점
- 인증 상태처럼 여러 페이지에서 공통으로 필요한 로직은 개별 페이지가 아닌 공통 모듈(`component.js`)에서 전역으로 관리해야 중복과 불일치를 줄일 수 있음
- UI 상태 변경이 필요한 다른 스크립트(`home.js` 등)와는 직접 참조 대신 커스텀 이벤트로 느슨하게 연결하는 방식이 유지보수와 확장에 유리함

---

# 5) 서브페이지 공통 헤더 아이콘 수정

## 1. 작업 내용
- 서브페이지 공통 헤더에서 불필요하게 노출되던 선물함 이동 아이콘 제거
- 깨져 보이던 '더보기' 아이콘을 '주문내역' 아이콘으로 교체
- 작업 중 발견한 아이콘 클래스 오타 수정

## 2. 마주한 문제
- 현재 페이지가 선물함 페이지임에도 서브페이지 공통 헤더에 선물함 이동 버튼이 그대로 노출되는 문제 발생
- 기존 '더보기' 아이콘(`fa-thin fa-arrow-left`)의 폰트가 깨져 보이는 문제 발생
- 아이콘 클래스에 `fa-solid fa-solid`와 같은 오타가 존재하여 정상적으로 렌더링되지 않을 가능성 존재

## 3. 상세 작업 및 문제 해결 과정

### 3-1) 불필요한 아이콘 제거
- 현재 페이지가 선물함 페이지임에도 서브페이지 공통 헤더에 선물함 이동 버튼이 노출되는 문제를 해당 아이콘 제거로 해결

### 3-2) 깨진 아이콘 교체 및 신규 기능 대비
- 폰트가 깨져 보이던 '더보기' 아이콘(`fa-thin fa-arrow-left`) 제거
- 추후 주문내역 기능 추가를 위해 탭을 '주문내역'으로 변경하고 아이콘을 `fa-solid fa-receipt`로 교체

## 4. 참고 및 검토 사항
- 수정된 파일: `public/js/component.js`
- 추후 해당 버튼에 주문내역(영수증) 페이지로 연결하는 라우팅 작업 필요

## 5. 배운 점
- 공통 컴포넌트에 하드코딩된 아이콘/버튼은 페이지별 컨텍스트(현재 위치)를 고려하지 않으면 불필요하거나 어색한 UI가 노출될 수 있음

---

# 6) CSS 리팩토링 (인라인 스타일 분리)

## 1. 작업 내용
- `mypage.html`, `giftuse.html`, `giftbox.html`, `complete.html` 내부의 `<style>` 태그 CSS 코드를 `public/css/style.css`로 통합
- 페이지별 네임스페이스(Namespace) 클래스를 적용해 동일한 이름의 클래스 충돌 방지
- 병합 과정에서 발견된 마이페이지 깜빡임(Flicker) 현상 개선

## 2. 마주한 문제
- CSS 코드가 각 HTML 파일 내부 `<style>` 태그에 흩어져 있어 유지보수가 어렵고, 스타일 관리가 분산됨
- `body`, `.tab-btn.active`, `.integrated-card`처럼 여러 페이지에서 동일한 이름의 클래스를 사용하고 있어, 이를 그대로 `style.css`에 병합할 경우 페이지 간 스타일이 서로 충돌해 기능·디자인이 깨질 위험 존재
- 마이페이지 진입 시 데이터 통신(API) 전에 빈 화면이나 기본값이 먼저 노출되는 깜빡임(Flicker) 현상 발생

## 3. 상세 작업 및 문제 해결 과정

### 3-1) HTML 파일 수정 (네임스페이스 클래스 추가 및 `<style>` 삭제)
- 각 HTML 파일의 `<body>` 태그에 고유 클래스를 추가하여 페이지를 명시하고, 기존 `<style>` 블록 삭제
- `mypage.html`: `<body class="page-mypage">`
- `giftuse.html`: `<body class="page-giftuse">`
- `giftbox.html`: `<body class="page-giftbox">`
- `complete.html`: `<body class="page-complete">`

### 3-2) `style.css` 병합 및 충돌 방지 처리
- 추출한 각 CSS 코드를 `style.css` 최하단에 병합하되, 해당 페이지에서만 스타일이 적용되도록 최상위 선택자를 페이지 클래스로 감싸서(prefix) 적용
- 각 파일의 공통 속성이 필요한 부분은 예외적으로 충돌 여부 확인 후 적용

**예시 (`giftuse.html` 스타일 변환)**
```css
/* 변경 전 (giftuse.html 내부) */
body { background-color: #f2f2f2; }
.main-content { padding-left: 0 !important; }

/* 변경 후 (style.css 내부) */
body.page-giftuse { background-color: #f2f2f2; }
.page-giftuse .main-content { padding-left: 0 !important; }
```
- 위 방식으로 다른 페이지에 영향을 주지 않고 안전하게 CSS를 하나로 통합

### 3-3) 마이페이지 깜빡임(Flicker) 현상 개선
- 데이터 통신(API) 전에 빈 화면이나 기본값이 노출되는 문제를 해결하기 위해 로딩 완료 전까지 body를 숨김 처리(`opacity`, `visibility`)하도록 수정
- `mypage.js`에서 유저 데이터 패칭 완료 후 화면이 부드럽게 렌더링되도록 로직 추가

### 3-4) 검증
- 수정된 4개 페이지(`mypage`, `giftuse`, `giftbox`, `complete`)를 로컬 서버에서 렌더링하여 레이아웃·배경색이 깨지지 않았는지 교차 확인

## 4. 참고 및 검토 사항
- 수정된 파일
  - `public/mypage.html`, `public/giftuse.html`, `public/giftbox.html`, `public/complete.html`: 인라인 스타일 제거 및 body 네임스페이스 추가
  - `public/css/style.css`: 각 페이지 전용 스타일 코드 병합
  - `public/js/mypage.js`: 유저 데이터 패칭 완료 후 화면이 부드럽게 렌더링되도록 로직 추가
- 확인 사항
  - [x] 각 페이지 레이아웃이 기존과 동일하게 유지되는지 확인
  - [x] 마이페이지 진입 시, 미로그인 리다이렉트나 데이터 렌더링 과정에서 깜빡임이 없는지 확인

## 5. 배운 점
- 여러 페이지의 CSS를 하나의 파일로 병합할 때는 클래스명 중복 여부를 사전에 파악하고, 네임스페이스 패턴으로 스코프를 명확히 분리해야 예상치 못한 스타일 충돌을 방지할 수 있음
- 데이터 패칭이 필요한 화면은 로딩 완료 시점과 화면 표시 시점을 분리해서 제어해야 깜빡임 없는 자연스러운 사용자 경험을 제공할 수 있음

---

# 7) 마이페이지 정책 오버레이 구현 및 문구 수정

## 1. 작업 내용
- 마이페이지 하단 이용 정책·패널티 정책·개인정보처리방침 버튼에 풀스크린 오버레이 UI 3종 구현
- 각 버튼-오버레이-닫기 버튼 간 토글 이벤트 연동
- 임시 텍스트로 배치했던 정책 본문을 실제 정책 내용으로 교체하고 서비스명·불필요 조항 정리

## 2. 마주한 문제
- 마이페이지 하단의 이용 정책, 패널티 정책, 개인정보처리방침 버튼이 클릭해도 아무 동작을 하지 않는 상태였음
- 실제 정책 문구가 확정되지 않아 UI 구현 단계에서는 본문 콘텐츠를 채울 수 없었음
- 이후 정책 문구를 반영하는 과정에서, 기본 템플릿에 있던 `[서비스명]` 같은 플레이스홀더 문구와 서비스와 무관한 불필요 조항(개인정보 보호책임자 등)이 그대로 남아 문맥이 어색했음

## 3. 상세 작업 및 문제 해결 과정

### 3-1) 정책 오버레이 UI 구현
- 마이페이지 하단의 이용 정책, 패널티 정책, 개인정보처리방침 버튼 클릭 시 나타나는 풀스크린 오버레이 창 3개 추가
- 각 버튼 클릭 시 해당 정책 오버레이가 부드럽게 나타나고, 좌측 상단 '뒤로가기' 버튼 클릭 시 닫히도록 자바스크립트 이벤트 연동
- 실제 정책 텍스트가 확정되기 전까지 사용할 수 있도록 본문 영역에 `텍스트 놓일 곳` 임시 문구 배치

**수정된 파일**
- `public/mypage.html`
  - 각 정책 버튼(a 태그)에 이벤트 연동을 위한 고유 `id` 추가
  - 검색창과 동일한 레이아웃 형태(`search-overlay` 클래스 활용)의 오버레이 마크업 3종 추가
- `public/js/mypage.js`
  - 각 버튼과 오버레이, 닫기 버튼 간의 `click` 이벤트 매핑 로직 추가

### 3-2) 정책 오버레이 문구 1차 수정
- 임시 텍스트로 비워두었던 정책(이용정책, 패널티 정책, 개인정보처리방침) 오버레이 내부에 실제 정책 내용 반영
- 기본 템플릿의 `[서비스명]` 임시 문구를 실제 서비스명인 `익산 기프트`로 일괄 변경
- 불필요한 제목 넘버링(1. 2. 3.)과 불필요한 조항(개인정보 보호책임자 등)을 삭제하여 문맥을 자연스럽게 다듬음

**수정된 파일**
- `public/mypage.html`: 정책 오버레이(`policy-terms-overlay`, `policy-penalty-overlay`, `policy-privacy-overlay`) 본문 텍스트 수정

## 4. 참고 및 검토 사항
- [x] 이용 정책 / 패널티 정책 / 개인정보처리방침 버튼 클릭 시 올바른 오버레이 창이 열리는지 확인
- [x] 오버레이 내부 좌측 상단의 화살표 버튼을 누르면 창이 정상적으로 닫히는지 확인
- [x] 각 정책 오버레이를 열었을 때 서비스명(익산 기프트)이 올바르게 표시되는지 확인
- [x] 어색한 문맥이나 오타가 없는지 확인

## 5. 배운 점
- UI 뼈대(구조·이벤트)와 실제 콘텐츠(텍스트)는 단계를 나눠 진행하면, 콘텐츠가 확정되지 않은 상태에서도 기능 구현을 먼저 완료하고 이후 내용만 교체하는 방식으로 유연하게 작업할 수 있음
- 템플릿 기반으로 문서를 작성할 때는 서비스명 등 플레이스홀더뿐 아니라, 서비스 특성과 맞지 않는 불필요한 조항까지 함께 점검해야 완성도 있는 결과물이 됨

---

# 마이페이지(선물함) 구매 내역 카운트 백엔드 동적 연동

## 1. 작업 내용
- 마이페이지(선물함) 내 하드코딩되어 있던 구매 내역 카운트를 백엔드 연동을 통해 동적으로 표시되도록 구현
- 전체, 나에게 선물, 받은 선물, 사용 완료 카운트를 개별 식별 가능하도록 DOM 구조 정비
- API 호출 방식을 개선하고, 실패 시 대비한 예외 처리 로직 추가

## 2. 마주한 문제
- 구매 내역 카운트(전체, 나에게 선물, 받은 선물, 사용 완료)가 실제 데이터가 아닌 하드코딩된 값으로 표시되고 있어 서버 데이터와 무관하게 항상 고정된 수치를 보여줌
- 각 카운트를 개별적으로 갱신할 DOM 식별자가 없어 상태별 값을 동적으로 매핑하기 어려움
- 기존 `/api/gifts?status=unused`처럼 상태별로 별도 호출할 경우 카운트 종류만큼 네트워크 요청이 늘어나는 비효율 발생
- 네트워크 장애나 API 응답 실패 시 화면이 깨지거나 빈 텍스트로 노출될 위험 존재

## 3. 상세 작업 및 문제 해결 과정

### 3-1) DOM 요소 식별자 추가 (`mypage.html`)
- 전체, 나에게 선물, 받은 선물, 사용 완료 카운트를 개별적으로 업데이트하기 위해 각각의 `<span class="history-count">`에 고유 ID 부여

### 3-2) 카운트 동적 갱신 및 API 호출 최적화 (`mypage.js`)
- 기존의 `/api/gifts?status=unused` 단일 호출을 `/api/gifts` 전체 목록 호출로 변경하여, 한 번의 네트워크 요청으로 전체 데이터를 받아오도록 수정
- 받아온 데이터를 `filter` 함수를 통해 상태별(나에게 선물 여부, 사용 완료 여부 등)로 분류한 후 각각의 DOM 요소에 개수 매핑

### 3-3) 오류 예외 처리 추가
- 네트워크 장애나 API 응답 실패 시 화면이 깨지거나 빈 텍스트로 보이지 않도록 `catch` 블록 내에서 모든 카운트를 `0`으로 표시하는 예외 처리 로직 추가

## 4. 참고 및 검토 사항
- 구매 내역 카운트가 하드코딩 값이 아닌 실제 서버 데이터 기준으로 동적 표시됨
- API 호출을 1회로 통합하여 네트워크 요청 최적화
- API 실패 상황에서도 화면 깨짐 없이 안정적으로 동작

## 5. 배운 점
- 여러 상태별 데이터가 필요한 경우, 상태마다 별도 API를 호출하기보다 전체 데이터를 한 번에 받아 클라이언트에서 분류하는 방식이 네트워크 효율 면에서 유리할 수 있음
- 외부 API에 의존하는 화면 요소는 항상 실패 상황을 가정하고 기본값(fallback)을 정의해 두어야 사용자에게 깨진 화면을 노출하지 않을 수 있음

---

# 마이페이지 프로필 공유 URL 복사 및 토스트 알림 구현

## 1. 작업 내용
- 마이페이지 내 '프로필 공유' 버튼 클릭 시, 현재 접속 중인 페이지의 URL을 클립보드에 복사하는 기능 구현
- 복사 완료 시 사용자에게 시각적 피드백을 주는 토스트 팝업(Toast Notification) 기능 추가

## 2. 마주한 문제
- 클립보드 복사 API(`navigator.clipboard.writeText`)는 최신 브라우저·보안 환경(HTTPS)에서만 동작하여, HTTP 비보안 환경이나 구형 브라우저에서는 복사가 실패할 가능성 존재
- 복사 성공 여부를 사용자가 알 수 있는 시각적 피드백이 없어, 버튼 클릭 후 실제로 복사됐는지 확인하기 어려움
- 사용자가 토스트 팝업이 사라지기 전(2초 이내)에 공유 버튼을 연속 클릭할 경우, 기존 타이머와 새 타이머가 겹치면서 페이드아웃 애니메이션이 꼬이는 문제 발생 가능성 존재

## 3. 상세 작업 및 문제 해결 과정

### 3-1) 현재 URL 클립보드 복사 로직 구현 (`mypage.js`)
- `window.location.href`를 활용하여 로컬/배포 환경에 상관없이 현재 활성화된 브라우저 주소를 동적으로 캡처하도록 구현
- 최신 API인 `navigator.clipboard.writeText`를 우선적으로 사용
- HTTP 비보안 환경이나 구형 브라우저를 대비해 `document.execCommand('copy')` Fallback 로직을 적용하여 호환성 극대화

### 3-2) 토스트 팝업 알림 UI 및 애니메이션 처리 (`style.css`, `mypage.js`)
- 복사 성공 시 화면 하단 최상단 레이어(`z-index: 9999`)에 어두운 반투명 배경의 "클립보드에 복사되었습니다!" 알림이 뜨도록 `.toast-notification` CSS 스타일 신규 작성
- 팝업 노출 시 `setTimeout`을 통해 정확히 2초(2000ms) 뒤 페이드아웃 되도록 구현
- 사용자가 2초 이내에 공유 버튼을 연속으로 클릭할 경우, 기존 타이머를 `clearTimeout`으로 초기화하고 CSS Reflow를 강제 발생시켜 팝업 애니메이션이 꼬이는 버그를 원천 차단

## 4. 참고 및 검토 사항
- 수정된 파일: `mypage.js`, `style.css`
- 클립보드 복사 방식은 최신 API를 우선 시도하고 실패 시 Fallback으로 전환하는 이중 구조로 호환성 확보

## 5. 배운 점
- 클립보드 접근처럼 브라우저 환경(HTTPS 여부, 브라우저 버전)에 따라 지원 여부가 갈리는 기능은 최신 API 단일 사용이 아닌 Fallback 로직을 함께 준비해야 실제 서비스 환경에서 안정적으로 동작함
- 반복 클릭 등 사용자의 예외적인 상호작용까지 고려하지 않으면, 정상 동작하던 애니메이션도 특정 시나리오에서 꼬일 수 있으므로 타이머 초기화 같은 방어 로직이 필요함

---

# 마이페이지 자바스크립트 안정성·보안·성능 최적화

## 1. 작업 내용
- 코드 리뷰를 통해 식별된 마이페이지 내부의 잠재적인 버그 요소 제거
- 사용자 경험(UX) 극대화를 위한 자바스크립트 최적화 진행
- DOM 셀렉터 안정화, 로그아웃 시 캐시 초기화, 유저 데이터 프리패치 3가지 개선 작업 수행

## 2. 마주한 문제
- 설정 버튼, 로그아웃 버튼 등을 `querySelector`로 HTML 속성(`aria-label` 등)이나 다중 클래스에 의존해 찾고 있어, 마크업이 조금만 바뀌어도 셀렉터가 깨질 수 있는 불안정한 구조였음
- 캐싱 처리된 전역 변수 `cachedUserData`가 로그아웃 이후에도 메모리에 남아있을 수 있는 Edge Case가 존재해, 보안 관점에서 잠재적 위험 요소로 식별됨
- 네트워크 환경이 느린 곳에서 사용자가 '프로필 관리'나 '로그인 정보' 버튼을 눌렀을 때, API 응답을 기다리는 동안 지연(Delay)이 발생해 오버레이 창이 바로 뜨지 않는 UX 문제 존재

## 3. 상세 작업 및 문제 해결 과정

### 3-1) [안정성] 취약한 DOM 셀렉터 ID 기반으로 개선 (`mypage.html`, `mypage.js`)
- 기존 `querySelector`로 HTML 속성(`aria-label` 등)이나 다중 클래스에 의존하여 요소를 찾던 불안정한 방식 개선
- 설정 버튼과 로그아웃 버튼에 명시적인 ID(`btn-settings-open`, `btn-settings-logout`)를 부여하고 `getElementById`로 안전하게 바인딩하여 렌더링 성능과 유지보수성 향상

### 3-2) [보안] 로그아웃 시 캐시 메모리 초기화 (`mypage.js`)
- 캐싱 처리된 전역 변수 `cachedUserData`가 로그아웃 이후에도 메모리에 잔존할 수 있는 Edge Case를 방지
- 로그아웃 버튼 클릭 이벤트 발생 즉시 해당 변수를 `null`로 초기화하는 로직 추가

### 3-3) [성능/UX] 유저 데이터 백그라운드 프리패치(Pre-fetch) 적용 (`mypage.js`)
- 네트워크 환경이 느린 곳에서 사용자가 '프로필 관리'나 '로그인 정보' 버튼을 눌렀을 때 API 응답 대기 시간(Delay)이 발생하는 문제 해결
- 페이지 렌더링 직후(가장 하단) 백그라운드에서 `ensureUserData()`를 선제적으로 한 번 호출하도록 구성
- 사용자가 버튼을 클릭하는 순간 지연 시간(0.1초 미만) 없이 즉각적으로 오버레이 창이 뜨도록 UX 개선

## 4. 참고 및 검토 사항
- 수정된 파일: `mypage.html`, `mypage.js`
- 세 가지 개선 사항은 각각 안정성, 보안, 성능/UX 관점에서 독립적으로 적용됨

## 5. 배운 점
- HTML 속성이나 클래스명에 의존한 DOM 셀렉터는 마크업 변경에 취약하므로, 상호작용이 중요한 요소일수록 명시적인 ID 기반 셀렉터를 사용하는 것이 유지보수 측면에서 안전함
- 로그아웃처럼 사용자 상태가 전환되는 시점에는 화면 갱신뿐 아니라 메모리에 남아있는 캐시 데이터까지 함께 정리해야 보안상 허점을 방지할 수 있음
- 사용자가 실제로 필요로 하는 시점보다 앞서 데이터를 미리 가져오는 프리패치 전략은, 네트워크 지연이 체감되는 상황에서 UX를 크게 개선할 수 있는 효과적인 방법임

---

# FE2 작업 문서화 핵심 정리

## 작업하면서 알게된 점

### 1. 타이밍 경쟁(Race Condition)은 순서를 맞추는 게 아니라 신호로 없애야 한다
- `component.js`의 동적 DOM 주입과 페이지 스크립트의 실행 순서가 보장되지 않아 이벤트 바인딩이 누락되는 문제가 반복적으로 발생
- `DOMContentLoaded`처럼 "언제 실행될지"에 의존하는 방식은 비동기 주입 앞에서 취약함을 확인
- `header:ready` 같은 커스텀 이벤트로 완료 신호를 명시적으로 전달하면, 타이밍을 맞추려 애쓰지 않고도 경쟁 자체를 제거할 수 있음

### 2. 여러 페이지에서 공통으로 필요한 로직은 공통 모듈에서 전역으로 관리해야 한다
- 로그인 상태 UI가 특정 페이지에만 존재하면, 다른 서브 페이지에서는 상태가 반영되지 않는 문제가 발생
- 페이지별로 인증 체크를 각각 구현하면 코드 중복과 유지보수 부담이 커짐
- `component.js`처럼 여러 페이지가 공유하는 파일에 전역 점검 로직을 두면 중복과 불일치를 줄일 수 있음

### 3. 동일한 이름의 클래스를 여러 페이지에서 쓰면 CSS 병합 시 충돌 위험이 크다
- `body`, `.tab-btn.active` 같은 흔한 클래스명이 여러 페이지에 흩어져 있으면, 한 파일로 합칠 때 서로 다른 페이지의 스타일이 충돌할 수 있음
- 페이지별 네임스페이스 클래스(`page-mypage` 등)로 스코프를 분리해야 안전하게 병합 가능

### 4. 상태별 데이터는 여러 번 나눠 호출하기보다 한 번에 받아 분류하는 편이 효율적이다
- 상태마다 별도 API를 호출하면 카운트 종류만큼 네트워크 요청이 늘어나 비효율 발생
- 전체 데이터를 한 번에 받아 클라이언트에서 `filter`로 분류하는 방식이 네트워크 측면에서 더 나음

### 5. 브라우저 환경에 따라 지원 여부가 갈리는 기능은 반드시 Fallback이 필요하다
- `navigator.clipboard.writeText`는 HTTPS·최신 브라우저에서만 동작하므로, 비보안 환경이나 구형 브라우저에서는 실패 가능
- 최신 API를 우선 시도하고 실패 시 대체 로직(`document.execCommand('copy')`)으로 전환하는 이중 구조가 실제 서비스 환경에서 안정적임

### 6. HTML 속성이나 클래스명에 의존한 셀렉터는 마크업 변경에 취약하다
- `querySelector`로 `aria-label`이나 다중 클래스를 참조하면 마크업이 조금만 바뀌어도 쉽게 깨짐
- 상호작용이 중요한 요소일수록 명시적인 ID와 `getElementById` 기반 셀렉터가 유지보수에 안전함

---

## 작업 Tip

### 1. 커스텀 이벤트로 DOM 준비 완료를 알리기
```javascript
// 주입이 끝난 쪽에서 신호 발생
document.dispatchEvent(new Event('header:ready'));

// 사용하는 쪽에서 신호 구독
document.addEventListener('header:ready', async () => {
  // 동적으로 삽입된 요소를 여기서 안전하게 참조
});
```

### 2. 동적 삽입 요소는 이벤트 위임(Event Delegation)으로 바인딩
- 아직 생성되지 않은 요소는 직접 바인딩할 수 없으므로, `document` 레벨에서 버블링을 이용해 클릭을 감지
```javascript
document.addEventListener('click', (e) => {
  const target = e.target.closest('#btn-search-open');
  if (target) {
    // 동적 삽입 요소에 대한 처리
  }
});
```

### 3. CSS 병합 시 페이지 클래스를 프리픽스로 감싸기
```css
/* 변경 전 */
body { background-color: #f2f2f2; }

/* 변경 후 */
body.page-giftuse { background-color: #f2f2f2; }
```

### 4. 로그아웃 등 상태 전환 시점에는 캐시도 함께 초기화
- 화면 갱신뿐 아니라 메모리에 남은 캐시 변수(`cachedUserData` 등)를 `null`로 초기화해야 보안 허점을 방지

### 5. 자주 쓰일 데이터는 필요 시점보다 미리 프리패치(Pre-fetch)
- 페이지 렌더링 직후 백그라운드에서 데이터를 선제적으로 호출해두면, 실제 버튼 클릭 시 지연 없이 즉각적인 UX 제공

### 6. 외부 API 실패에 대비한 기본값(fallback) 항상 정의
- `catch` 블록에서 카운트를 `0`으로 표시하는 등, 실패 시에도 화면이 깨지지 않도록 기본 처리 필요

### 7. 반복 클릭 등 예외적 상호작용까지 고려해 타이머 초기화
- 애니메이션이 진행 중일 때 같은 동작이 재실행되면 `clearTimeout`으로 기존 타이머를 초기화하고 Reflow를 강제 발생시켜 애니메이션 꼬임 방지