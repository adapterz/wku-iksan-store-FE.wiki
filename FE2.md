## 포트 충돌 해결 및 프록시 설정 추가

### 결론
프론트엔드/백엔드 포트 충돌 문제를 해결하고, API 통신을 위한 프록시 설정을 추가함.

### 작업내용
- 프론트엔드 기본 구동 포트를 3000에서 8080으로 변경
- `http-proxy-middleware`를 이용한 백엔드 API 프록시 설정 추가, `pathFilter: '/api'` 옵션 적용

### 마주한 문제와 해결 방향
- 프론트엔드와 백엔드 서버 포트가 동일(3000)하여 EADDRINUSE 충돌 발생 → `app.js`에서 프론트엔드 포트를 8080으로 변경
- 로컬 환경에서 프론트엔드가 백엔드 API로 요청 시 CORS 문제 발생 우려 → 프록시 설정으로 우회

### 상세 작업 및 문제 해결
- `app.js`의 프론트엔드 기본 구동 포트를 `3000` → `8080`으로 변경
- `http-proxy-middleware`를 사용하여 백엔드 포트(3000)로 요청을 포워딩하도록 프록시 구성
- `pathFilter: '/api'` 옵션을 적용하여 `/api` 경로가 포함된 요청만 백엔드로 라우팅되도록 설정
- `/api`가 포함되지 않은 정적 파일 요청 및 페이지 이동 요청은 프론트엔드 서버에서 직접 처리되도록 필터링 구성

### 결과
- `npm start` 실행 시 포트 충돌 없이 정상 구동 확인(FE: 8080, BE: 3000)
- 개발 환경에서 CORS 문제 없이 백엔드 API와 원활한 연동 테스트 가능

---

## 공통 UI 모듈화 및 버그 수정

### 결론
서브 페이지 헤더, 하단 네비게이션 바, 검색 오버레이를 `component.js` 기반 공통 모듈로 전환하고, '나에게 선물하기' 버튼 이동 오류를 수정함.

### 작업내용
- 서브 페이지 5종(giftbox, giftuse, complete, product, order) 상단 헤더를 `getSubHeaderHTML()`로 동적 렌더링
- 주요 페이지(index, mypage, giftbox, giftuse) 하단 네비게이션 바를 `getBottomNavHTML()`로 동적 삽입, product.html은 예외 처리
- 전체 페이지 검색 오버레이를 `getSearchOverlayHTML()`로 동적 삽입, 이벤트 위임 적용
- product.html '나에게 선물하기' 버튼 클릭 시 주문 페이지 미이동 버그 수정

### 마주한 문제와 해결 방향
- 헤더/하단 네비게이션 동적 삽입 후 버튼(뒤로가기, 탭 클릭) 이벤트가 정상 동작하지 않음 → 바인딩 순서를 동적 삽입 이후로 조정
- 동적 DOM 생성 시점 차이로 일부 페이지에서 검색 모달이 열리지 않음 → 전역 이벤트 위임 적용 및 `component.js`를 개별 스크립트보다 먼저 로드하도록 순서 정렬
- `order.html`, `complete.html`에 필요한 스크립트 선언 누락 → 스크립트 선언 보완
- product.html '나에게 선물하기' 버튼 클릭이 동작하지 않음 → 불필요한 바텀 시트 모달 및 드래그 이벤트 코드 제거 후 주문 페이지 직접 이동으로 수정

### 상세 작업 및 문제 해결

**서브 페이지 헤더 모듈화**
- `component.js`에 `getSubHeaderHTML()` 추가, 서브 페이지 5종의 하드코딩된 헤더 HTML 제거
- 누락된 스크립트 선언(`order.html`, `complete.html`) 보완
- 헤더 동적 삽입 후 뒤로가기 버튼(btn-back) 이벤트가 정상 동작하도록 바인딩 순서 조정

**하단 네비게이션 바 모듈화**
- `component.js`에 `getBottomNavHTML()` 추가, 주요 페이지의 하드코딩된 HTML 구조 제거
- 예외 페이지(product.html)는 `:not(.product-bottom-nav)` 선택자로 기존 UI 유지
- 동적 렌더링 완료 후 탭 클릭 라우팅 및 Active 상태 표시 스크립트가 실행되도록 바인딩 순서 조정
- 뷰마다 약 30줄씩 중복되던 코드를 단일 지점 관리 구조로 전환

**검색 오버레이 모듈화**
- `component.js`에 `getSearchOverlayHTML()` 추가, 하드코딩된 `#search-overlay` 영역을 제거하고 `<body>` 하단에 동적 삽입
- 전역 이벤트 위임을 적용하여 동적 DOM 생성 시 발생하던 검색창 열기/닫기 오류 해결
- `component.js`가 개별 스크립트보다 먼저 로드되도록 `<script>` 실행 순서 정렬

**주문 이동 버그 수정**
- `product.js` 내 불필요한 바텀 시트 모달 및 드래그 이벤트 코드 정리
- `.btn-bottom-buy` 클릭 시 `order.html?productId={id}&type=self`로 바로 이동하도록 수정

### 결과
- 헤더, 하단 네비게이션, 검색 오버레이 3종 공통 UI의 단일 지점 관리 구조 확보로 재사용성 및 유지보수성 향상
- 뒤로가기, 탭 클릭, 검색 모달 오픈/포커스, 예외 페이지 UI 유지 등 테스트 항목 전부 정상 동작 확인
- '나에게 선물하기' 클릭 시 동작하지 않던 크리티컬 버그 수정으로 주문 퍼널 정상화

---

## 공통 컴포넌트 렌더링 타이밍 경쟁 이슈 해결

### 결론
`complete.html`/`giftbox.html`에서 헤더 버튼이 클릭되지 않던 문제를 `header:ready` 커스텀 이벤트 기반 구독 방식으로 해결함.

### 작업내용
- `component.js`에서 헤더/네비게이션 HTML 주입 완료 직후 `header:ready` 커스텀 이벤트 dispatch
- `complete.js`, `giftbox.js`의 `DOMContentLoaded` 리스너를 `header:ready` 구독으로 변경
- 파싱 시점에 즉시 실행되던 하단 네비게이션(`.nav-item`) 이벤트 바인딩 로직을 `header:ready` 콜백 내부로 이동

### 마주한 문제와 해결 방향
- `component.js`는 `defer`로 로드되나 `complete.js`/`giftbox.js`는 `defer`가 없어, 뒤로가기 버튼(`#btn-back`)과 검색 버튼(`#btn-search-open`)이 클릭되지 않는 문제 발생
- 원인은 실행 순서: `complete.js`가 먼저 실행되어 `DOMContentLoaded` 리스너 A(버튼 바인딩)가 등록되지만 이 시점엔 헤더가 비어있어 `#btn-back`이 `null`로 반환되어 바인딩이 조용히 스킵됨. 이후 `component.js`의 리스너 B(헤더 주입)가 실행되지만 A는 다시 실행되지 않아 버튼이 끝내 바인딩되지 않음
- `swap_scripts.js`로 스크립트 태그 위치만 변경하는 방식은 `defer` 스크립트가 태그 위치와 무관하게 파싱 완료 후 실행되므로 해결되지 않음을 확인
- 해결 방법으로 두 가지를 검토: (1) `complete.js`, `giftbox.js`에 `defer` 추가하여 문서 순서대로 실행 보장 (2) `component.js`가 헤더 주입 완료 시 커스텀 이벤트를 dispatch하고 페이지 스크립트가 이를 구독하는 방식. 타이밍 경쟁 자체를 제거하는 견고함을 고려해 방법 2 채택

### 상세 작업 및 문제 해결
- `component.js`에서 헤더 및 네비게이션 HTML 주입이 끝난 직후 `document.dispatchEvent(new Event('header:ready'))` 호출
- `complete.js`, `giftbox.js`에서 `DOMContentLoaded` 리스너를 제거하고 `header:ready` 이벤트 리스너로 대체하여 그 안에서 `#btn-back` 등 버튼 바인딩 수행
- 파일 하단에 전역으로 분리되어 파싱 시점에 즉시 실행되던 하단 네비게이션(`.nav-item`) 이벤트 바인딩 로직을 `header:ready` 콜백 내부로 이동시켜, 동적으로 주입된 네비게이션 요소를 안전하게 참조하도록 보장
- `product.js`, `order.js` 등 이미 `defer`가 명시된 다른 서브페이지 스크립트는 `component.js` 이후 순차 실행이 보장되어 동일한 타이밍 이슈가 없음을 교차 검증

### 결과
- `complete.html`, `giftbox.html`에서 뒤로가기 및 검색 버튼 클릭 정상 동작 확인
- 타이밍 경쟁 자체를 제거하는 방식을 적용하여 네트워크/로딩 지연 환경에서도 버튼 이벤트가 안전하게 바인딩됨을 확보

---

## 중복 및 데드 코드(이벤트 리스너) 일괄 제거

### 결론
PR #3 리뷰에서 지적된 뒤로가기 버튼, 검색창, 하단 네비게이션 관련 중복/데드 코드를 전부 확인하여 삭제 완료.

### 작업내용
- `complete.js`, `giftbox.js`에 남아있던 `#btn-back` 중복 이벤트 리스너 제거
- `complete.js`, `giftbox.js`의 검색 오버레이 열기/닫기 중복 로직 제거
- `giftbox.js`의 하단 네비게이션(`.nav-item`) 데드 코드 제거

### 마주한 문제와 해결 방향
- `component.js`가 모든 서브페이지의 `#btn-back` 버튼 이벤트를 이미 처리하고 있음에도 `complete.js`/`giftbox.js`에서 동일 버튼에 별도 이벤트를 중복 바인딩하여, 조건 불일치로 `history.back()`이 중복 호출되거나 예측 불가능한 화면 전환이 발생할 수 있는 문제 확인 → 페이지별 스크립트의 중복 블록 삭제
- `complete.js`/`giftbox.js`가 검색 오버레이에 `show` 클래스를 토글하나 실제 CSS에는 `open` 클래스만 정의되어 있어 해당 코드가 죽은 코드로 존재, 실제 동작은 `component.js`가 담당 → 혼란 방지를 위해 중복 코드 삭제
- `giftbox.js`에 `header:ready` 시점에 `.nav-item` 클릭 이벤트를 등록하는 코드가 있으나, 하단 네비게이션은 `component.js`에서 헤더보다 나중에 렌더링되어 해당 시점엔 요소가 존재하지 않아 빈 목록을 대상으로 동작하는 데드 코드였음 → `component.js`의 `initNavGroup`이 이미 올바른 타이밍에 처리 중이므로 해당 코드 제거

### 상세 작업 및 문제 해결
- `complete.js`, `giftbox.js` 내 `#btn-back` 클릭 이벤트 리스너 할당 블록 삭제, `component.js`가 전역적으로 단일 담당하도록 정리
- `complete.js`, `giftbox.js` 내 검색 오버레이 `show` 클래스 토글 로직 삭제, `component.js`의 `open` 클래스 토글 로직만 유지
- `giftbox.js` 내 `header:ready` 콜백에서 `.nav-item`에 클릭 이벤트를 등록하던 코드 삭제

### 결과
- 세 가지 문제 모두 `component.js`로 관심사가 분리된 기능이 페이지별 스크립트에서 중복 처리되며 발생한 것으로 확인, 파편화된 잔여 코드 일괄 정리 완료
- `complete.js`, `giftbox.js`에는 각 페이지 고유 로직(주문 데이터 조회, 선물함 목록 로딩 등)만 남도록 정리

---

## 하단 네비게이션 로그인 상태 연동 및 UI/UX 개선

### 결론
상단 네비게이션에 있던 로그인 상태 관련 UI/기능을 하단 네비게이션 MY 탭으로 이관하고, 아이콘 표준화 및 렌더링 최적화를 진행함.

### 작업내용
- 상단 로그인 상태 버튼, 드롭다운, 로그아웃 UI 제거 및 하단 네비게이션 MY 탭으로 이관
- `component.js`에 전역 인증 상태 점검 로직(`checkGlobalAuthStatus`) 추가, `/api/auth/me` 기반 로그인/로그아웃 상태별 동적 UI 구현
- `home.js`의 팝업/로그아웃 잉여 코드 삭제, 맞춤 추천 문구 기능은 `auth:updated` 이벤트 구독으로 유지
- 로그인 상태 깜빡임 현상 개선을 위한 `localStorage` 캐싱 적용
- 하단 네비게이션 인라인 SVG를 FontAwesome 아이콘으로 교체, 아이콘 크기/색상/상태 점 레이아웃 조정
- 선물함 페이지 중복 아이콘 제거, 깨진 '더보기' 아이콘을 '주문내역' 탭으로 교체
- `style.css` 내 분산된 `.bottom-nav` 중복 코드 통합

### 마주한 문제와 해결 방향
- 페이지 새로고침 시 API 응답 대기 시간 동안 로그아웃 상태가 먼저 노출되는 깜빡임 현상 발생 → 로그인 성공 시 `localStorage`에 상태 캐싱, `getBottomNavHTML` 렌더링 시점에 캐시 데이터를 즉시 반영하도록 수정
- `style.css` 내 `.bottom-nav` 관련 코드가 780번대, 2200번대 두 군데로 분산되어 중복 관리되던 문제 → 하나로 통합하고 활성화 탭 효과를 상단 블록으로 병합
- `checkGlobalAuthStatus` 처리 후 `updateActiveStates()` 호출 누락으로 `localStorage` 값과 실제 인증 상태 불일치 시 하단 탭 하이라이트가 깨지는 문제 → 누락된 호출 추가로 해결
- 탭 활성화 시 `color: currentColor !important;`가 로그인 유저의 초록색 아이콘을 덮어씌워 디자인이 깨질 우려 → 해당 CSS 속성 삭제

### 상세 작업 및 문제 해결

**로그인 상태 및 인증 연동**
- `index.html`에서 상단 우측 로그인 상태 버튼(`#btn-login-status`), 드롭다운 팝업 UI(`#login-status-dropdown`), 로그아웃 버튼 제거
- `component.js`의 하단 네비게이션 MY 탭에 ID 부여, 전역 인증 상태 점검 로직(`checkGlobalAuthStatus`) 추가
- 모든 서브 페이지(`giftbox.html`, `complete.html` 등)에서 `/api/auth/me`로 유저 인증 체크
- 로그아웃 상태: 회색 빈 사람 아이콘(`fa-regular fa-user`), 텍스트 `login`, 클릭 시 `login.html` 이동
- 로그인 상태: 초록색 사람 아이콘(`fa-solid fa-user`), 상단 초록 점 노출, 텍스트 `my`, 클릭 시 `mypage.html` 이동
- `home.js`의 팝업/로그아웃 잉여 코드 전면 삭제
- 메인 페이지 맞춤 추천 문구("OOO님을 위한 추천 상품") 기능 유지를 위해 `component.js`가 발생시키는 `auth:updated` 커스텀 이벤트를 구독하도록 최적화

**UX 및 렌더링 최적화**
- 로그인 성공 시 `localStorage`에 상태 캐싱
- `getBottomNavHTML` 렌더링 시점에 캐시 데이터를 즉시 반영하여 깜빡임 현상 제거

**UI/UX 및 CSS 개선**
- 하단 네비게이션 인라인 SVG 코드를 FontAwesome 아이콘(`fa-icon`)으로 전면 교체, 불필요한 SVG CSS 삭제
- 아이콘 크기를 상단바와 통일감 있게 기존 기본 크기에서 20px로 확대
- 로그인 상태 표시용 초록색 컬러를 디자인 톤에 맞게 조정
- 로그인 유저 아이콘 색상 변경이 우선 적용되도록 CSS 우선순위 조정
- 상태 점(Status Dot)의 위치(top, right) 및 테두리(2px)를 수정하여 우측 상단에 입체적으로 떠 있는 레이아웃 구현
- 선물함 페이지 헤더의 중복 선물함 이동 아이콘 제거
- 깨진 '더보기' 아이콘(`fa-thin fa-arrow-left`) 제거, '주문내역' 탭으로 변경 및 아이콘 교체
- `style.css` 내 780번대, 2200번대로 분산되어 있던 `.bottom-nav` 관련 중복 코드를 하나로 통합, 활성화 탭 효과(`position: relative`, `::after` 밑줄 등)를 상단 블록으로 병합

**하단 탭 렌더링 동기화 오류 수정 (component.js)**
- 비동기로 로그인 상태를 확인(`checkGlobalAuthStatus`)하고 `myBtn.href`를 업데이트한 후 `updateActiveStates()`가 호출되지 않는 논리적 누락 존재
- `localStorage` 값과 실제 인증 상태가 다를 경우 하단 탭의 현재 위치(`.active`) 하이라이트가 깨지는 문제를 해결

**로그인 유저 아이콘 색상 유지 (style.css)**
- 로그인 상태에서 마이페이지 탭 활성화 시 의도된 초록색 아이콘이 유지되어야 하나, 탭 활성화 시 덮어씌워지던 검은색 속성(`color: currentColor !important;`)으로 디자인이 깨질 우려 존재
- 해당 코드를 삭제하여 로그인 유저 아이콘 색상이 정상 유지되도록 수정

### 결과
- 로그인 상태 UI가 하단 네비게이션 MY 탭으로 일원화되어 전역 서브 페이지에서 일관되게 동작
- 새로고침 시 로그인 상태 깜빡임 현상 해소
- 아이콘 체계가 FontAwesome으로 표준화되고 스타일 코드 중복 제거로 용량 최적화
- 후속 작업: 주문내역(영수증) 페이지 연결 라우팅 필요

---

## 로그아웃 캐시 삭제 누락 수정 및 죽은 CSS 정리

### 결론
로그아웃 시 `localStorage`의 `isLoggedIn` 캐시가 삭제되지 않던 버그를 수정하고, 더 이상 참조되지 않는 로그인 드롭다운 관련 CSS를 정리함.

### 작업내용
- `mypage.js` 로그아웃 핸들러에서 `localStorage`의 `isLoggedIn` 캐시 삭제 로직 추가
- `style.css` 내 상단 헤더 로그인 드롭다운 관련 죽은 CSS 코드 삭제

### 마주한 문제와 해결 방향
- 로그아웃 시 `localStorage`의 `isLoggedIn` 캐시가 삭제되지 않는 문제 발견: 로그인 성공 시 저장된 `isLoggedIn` 값이 인증 체크 실패 시에만 지워지고, `mypage.js`의 로그아웃 핸들러는 `/api/auth/logout` 호출 후 `login.html`로 리다이렉트만 할 뿐 해당 캐시를 지우지 않아, 로그아웃 직후 다른 페이지 이동 시 `checkGlobalAuthStatus()` 응답 전까지 하단 MY 탭이 잠깐 로그인 상태(초록 아이콘, 점, mypage.html 링크)로 그려지는 깜빡임 재발 및 오탭 시 마이페이지로 잘못 이동하는 문제 확인 → `mypage.js` 로그아웃 핸들러에서 `/api/auth/logout` 성공 직후 `login.html` 이동 전에 `localStorage.removeItem('isLoggedIn')` 추가로 해결
- 상단 헤더 로그인 드롭다운 HTML은 삭제되었으나 관련 CSS(`.login-status-dropdown`, `.login-status-nickname`, `.login-status-welcome`, `.login-status-divider`, `.login-status-logout`)가 `style.css`에 그대로 남아있는 죽은 코드 확인 → 더 이상 참조되지 않는 해당 CSS 코드 삭제

### 상세 작업 및 문제 해결

**로그아웃 캐시 삭제 누락 수정 (mypage.js)**
- 로그아웃 핸들러에서 `/api/auth/logout` 호출 성공 후, `login.html` 리다이렉트 전에 `localStorage.removeItem('isLoggedIn')` 추가
- 로그아웃 직후 하단 MY 탭이 일시적으로 로그인 상태로 표시되던 깜빡임 및 오탭 시 마이페이지 이동 문제 해결

**죽은 CSS 코드 정리 (style.css)**
- 더 이상 참조되지 않는 상단 헤더 로그인 드롭다운 관련 CSS(`.login-status-dropdown`, `.login-status-nickname`, `.login-status-welcome`, `.login-status-divider`, `.login-status-logout`) 전체 삭제

### 결과
- 로그아웃 후 하단 MY 탭 상태 표시 깜빡임 및 오탭으로 인한 잘못된 페이지 이동 문제 해소
- 사용하지 않는 CSS 제거로 스타일시트 용량 최적화 및 유지보수성 향상

---

## 마이페이지 프로필 관리 및 구조 개선

### 결론
마이페이지 프로필 관리, 서비스 정책, 구매 통계 기능을 완성하고, 오버레이 로직 모듈화 및 인라인 CSS 제거 등 유지보수성과 성능을 개선함.

### 작업내용
- 프로필 관리 오버레이 신설, 닉네임 API 연동 및 프로필 URL 클립보드 복사 기능(토스트 알림 포함) 추가
- 서비스 정책 3종(이용약관, 개인정보처리방침, 페널티 정책) 오버레이 구현 및 다중 트리거 연동
- 전체/받은/보낸/사용완료 선물 카운트 API 연동 및 '사용 완료' 통계 클릭 시 선물함 페이지 라우팅 연결
- 오버레이 열기/닫기 로직 공통 함수로 모듈화 및 유저 데이터 캐싱(Pre-fetch) 도입
- 인라인 CSS 전면 제거 및 초기 로드 시 렌더링 깜빡임(FOUC) 방지 로직 추가
- 사용하지 않는 레거시 UI(검수/스토어/판매자 메뉴, 팔로워 통계) 및 관련 CSS 삭제

### 상세 작업

**기능 추가**
- 프로필 관리 오버레이를 신설하여 닉네임 API를 연동하고, 사용자가 본인 계정 정보를 직관적으로 확인할 수 있도록 구현
- 프로필 URL 클립보드 복사 기능(토스트 알림 포함)을 추가하여 이벤트 공유 및 친구 초대 시 편의성 확보
- 하단 이용 정책 3종(이용약관, 개인정보처리방침, 페널티 정책) 오버레이를 구현하고, 하단 푸터 버튼과 '설정' 창 내부 양쪽에서 열리도록 다중 트리거 연동하여 접근 동선 확장
- 전체/받은/보낸/사용완료 선물 카운트 API를 연동하고, '사용 완료' 통계 클릭 시 선물함의 사용 완료 탭(`giftbox.html`)으로 바로 이동하도록 라우팅 연결하여 통계 수치와 상세 내역이 유기적으로 이어지도록 개선

**구조 개선 및 최적화**
- 각 오버레이마다 중복 작성되던 열기/닫기 스크립트를 공통 함수로 묶어 모듈화
- 오버레이 오픈 시 호출되는 유저 데이터를 로컬 변수에 캐싱 처리하여 동일 API의 불필요한 재호출 방지
- HTML 태그 내 하드코딩된 `style="..."` 인라인 속성을 모두 제거하고 외부 CSS로 분리
- 화면 초기 로드 시 발생하는 깜빡임 현상(FOUC) 방어 로직 추가
- 기획 변경으로 사용되지 않게 된 메뉴 3종(검수/스토어/판매자) 및 팔로워 통계 UI와 관련 CSS 클래스 전부 삭제

### 결과
- 마이페이지에서 프로필 관리, 서비스 정책 확인, 구매 통계 확인까지 주요 기능 완성
- 오버레이 로직 중복 제거 및 데이터 캐싱으로 유지보수성 향상과 불필요한 네트워크 호출 방지
- 인라인 CSS 제거로 HTML/CSS 역할 분리 및 디자인 일관성 확보, FOUC 방지로 부드러운 화면 전환 제공
- 데드 코드 제거로 파일 용량 및 로딩 성능 최적화

---

## PR 피드백 반영: 변수 스코프 및 캐싱 로직 개선

### 결론
리뷰에서 지적된 로그아웃 시 `ReferenceError` 발생 가능성, API 중복 호출, 오타, 미사용 CSS 4건을 모두 확인하여 수정 완료.

### 작업내용
- `mypage.js`의 `cachedUserData` 변수 선언 위치를 `DOMContentLoaded` 콜백 최상단으로 이동
- 페이지 초기 로드 시 조회한 유저 정보를 `cachedUserData`에 캐싱하여 재사용하도록 수정
- 패널티 정책 문구 오타('polygon' → '폭언') 수정
- `style.css` 내 미사용 `.policy-item` 등 관련 스타일 삭제

### 마주한 문제와 해결 방향
- `mypage.js`의 로그아웃 클릭 핸들러(83번째 줄)에서 `cachedUserData = null`을 사용하나, 실제 변수 선언(`let cachedUserData = null`)은 220번째 줄에 위치. 그 사이(129번째 줄)에 `/api/gifts` `await`가 있어, 해당 통신이 끝나기 전 로그아웃을 누르면 아직 선언되지 않은 변수를 참조해 `ReferenceError` 발생 가능. 이 에러가 `try/catch`보다 앞에서 발생해 캐치되지 않고, 이후 로그아웃 API 호출·`localStorage` 정리·페이지 이동이 통째로 실행되지 않는 문제 확인 → `let cachedUserData = null;` 선언을 `DOMContentLoaded` 콜백 최상단(로그아웃 핸들러 등록보다 먼저 실행되는 위치)으로 이동해 해결
- 페이지 로드 시 `/api/auth/me`로 유저 정보를 이미 호출함에도, "로그인 정보"/"프로필 관리" 오버레이를 처음 열 때 `ensureUserData()`가 이 결과를 재사용하지 않고 동일 API를 재호출하는 문제 확인 → 최초 호출 결과를 `cachedUserData`에 캐싱하여 재사용하도록 수정
- 패널티 정책 표에 "폭언"이 들어가야 할 자리에 "polygon"이 잘못 표기된 오타 확인 → 문구 수정
- 정책 그리드 섹션 HTML 삭제 이후 `style.css`의 `.policy-item` 관련 스타일이 참조되지 않는 죽은 코드로 남아있음 확인 → 해당 스타일 삭제

### 상세 작업 및 문제 해결

**변수 스코프 위치 조정 (mypage.js)**
- `let cachedUserData = null;` 선언을 `DOMContentLoaded` 이벤트 리스너 최상단으로 이동
- `/api/gifts` 등 비동기 API 응답 완료 전 로그아웃을 시도해도 변수가 선언되어 있어 `ReferenceError` 없이 캐시 초기화 및 로그아웃 플로우가 안전하게 처리되도록 개선

**사용자 정보 캐싱 로직 적용 (mypage.js)**
- 페이지 초기 로드 시 `/api/auth/me` 호출 결과를 `cachedUserData = user;`로 할당
- "로그인 정보", "프로필 관리" 오버레이 오픈 시 호출되는 `ensureUserData()`가 캐시된 데이터를 재사용하도록 하여 불필요한 API 중복 요청 방지

**오타 수정 (mypage.html)**
- 패널티 정책 문구의 'polygon'을 '폭언'으로 수정

**미사용 CSS 데드 코드 정리 (style.css)**
- 더 이상 사용되지 않는 `.policy-item`, `.policy-grid-section`, `.policy-grid` 관련 스타일 블록 전면 삭제

### 결과
- 네트워크 지연 환경에서도 로그아웃 기능이 안정적으로 동작함을 확인
- 유저 정보 조회 API 중복 호출 제거로 네트워크 효율성 개선
- 사용자 노출 정책 문구 오타 수정으로 정확성 확보
- 미사용 CSS 제거로 파일 용량 및 유지보수성 개선

---

## 회원가입 유효성 검사 고도화 및 UI 리팩토링

### 결론
회원가입 페이지의 유효성 검사 로직을 백엔드 명세에 맞게 고도화하고, 인라인 스타일 제거 및 공통 헤더 모듈화 등 웹 표준과 접근성을 강화함.

### 작업내용
- 이메일/비밀번호/닉네임 검사 로직을 `validateForm` 함수로 분리
- 백엔드 에러 코드를 각 입력칸 하단에 인라인으로 매핑하여 표시(`errorTarget`)
- 비밀번호 입력 시 실시간 유효성 검사 및 에러 피드백 고도화
- 하드코딩된 인라인 스타일 제거 및 CSS 클래스화
- 공통 헤더(`component.js`) 연동 및 홈 버튼 라우팅 이벤트 삭제
- 웹 표준 준수(`autocomplete` 속성 수정) 및 A11y 강화(`aria-invalid`, `aria-live`)

### 마주한 문제와 해결 방향
- 서버(DB)에서 반환하는 에러 코드(`EMAIL_ALREADY_EXISTS`, `COMMON_PASSWORD`, `NICKNAME_ALREADY_EXISTS`)가 전역 에러 박스에 표시되어, 중복 이메일이나 흔한 비밀번호 입력 시 사용자가 어느 칸이 문제인지 즉각 파악하기 어려운 문제 → 각 입력칸(`document.getElementById`) 바로 아래에 붉은색으로 렌더링하도록 로직 추가
- 비밀번호 입력 규칙 위반 여부를 "가입하기" 버튼을 눌러야만 알 수 있어 불필요한 서버 통신과 사용자 피로도 발생 → 비밀번호 `input` 이벤트에서 타이핑 즉시 강도 표시 및 구체적인 에러(8자 미만, 공백 포함 등)를 실시간 렌더링하고, 조건 충족 시 실시간으로 에러 텍스트 제거(`clearPasswordError`)
- `signup.html`에 `<p style="...">` 형태의 인라인 스타일이 남용되어 CSSOM 렌더링 성능 저하 및 CSP 위반 소지 존재 → 인라인 스타일 제거 후 `style.css`에 `.auth-inline-error`, `.auth-header` 등 클래스로 분리
- 하드코딩된 헤더로 인해 다른 페이지(마이페이지, 로그인 등)와 헤더 디자인 및 로직(뒤로가기, 돋보기 기능)이 중복 관리되는 문제 → `component.js`를 통한 공통 서브 헤더 동적 마운트로 전환, `signup.js` 내 불필요해진 홈 버튼 라우팅 이벤트 삭제
- 닉네임 입력칸의 `autocomplete="nickname"`이 웹 표준에 없는 비표준 속성으로 브라우저 비밀번호 관리자 연동이 정상 동작하지 않는 문제 → `autocomplete="username"`으로 변경, `aria-invalid`/`aria-live` 속성을 함께 제어하여 스크린 리더 환경에서도 에러 인지 가능하도록 개선

### 상세 작업 및 문제 해결

**유효성 검사 모듈화**
- 이벤트 리스너 내부에 혼재되어 있던 이메일/비밀번호/닉네임 검사 로직을 `validateForm` 함수로 분리
- 백엔드 검증 규칙(길이, 공백, 정규식 등)과 100% 일치하도록 검증 체계 정비

**백엔드 에러 코드 인라인 매핑**
- 서버 에러 코드를 전역 에러 박스 대신 각 입력칸 바로 아래에 표시하도록 `errorTarget` 로직 추가

**비밀번호 실시간 유효성 검사**
- 비밀번호 `input` 이벤트 리스너를 고도화하여 강도 표시와 함께 하단 실시간 에러 텍스트 렌더링
- 조건 충족 시 `clearPasswordError`로 실시간 에러 텍스트 제거

**인라인 스타일 제거 및 CSS 클래스화**
- `signup.html` 내 `<p style="...">` 인라인 스타일 전면 제거
- `style.css`에 `.auth-inline-error`, `.auth-header` 등 클래스로 분리

**공통 헤더 모듈화**
- 하드코딩된 투명 헤더 태그 제거, `<script src="js/component.js">` 삽입으로 공통 서브 헤더 동적 마운트
- `signup.js` 내 불필요해진 홈 버튼 라우팅 이벤트 삭제

**웹 표준 및 A11y 강화**
- 닉네임 입력칸의 `autocomplete="nickname"`을 `autocomplete="username"`으로 변경
- 에러 발생 시 `aria-invalid`, `aria-live` 속성이 완벽히 제어되도록 수정

### 결과
- 프론트엔드 규칙(형식, 길이) 위반 시 Submit 차단 및 각 입력칸 하단 에러 표시 정상 확인
- 중복 이메일 등 백엔드 409 에러 발생 시 각 입력칸 하단 에러 표시 및 글로벌 에러 폴백 작동 확인
- 비밀번호 타이핑 시 실시간 조건 검사 및 강도 뱃지 정상 렌더링 확인
- CSS 클래스 분리 후 디자인 규격 및 공통 헤더 렌더링 정상 작동 확인

---

## PR 피드백 반영: 접근성, 인라인 스타일, 에러 매핑 개선

### 결론
PR 리뷰에서 지적된 스크린리더 접근성 문제, 인라인 스타일 잔존, 백엔드 에러 코드 매핑 부족 3건을 모두 반영 완료.

### 작업내용
- 비밀번호 실시간 검증 시 `aria-live` 속성을 `assertive`에서 `polite`로 변경, 불필요한 재발화 및 중복 포커스 호출 방지
- `signup.html`/`signup.js`에 남아있던 인라인 스타일을 전면 제거하고 CSS 클래스(`classList`) 기반 제어로 전환
- 접두어 기반 `getErrorTarget` 헬퍼 함수를 도입하여 백엔드 에러 코드-필드 매핑을 동적으로 처리

### 마주한 문제와 해결 방향
- `signup.js`의 password `input` 리스너에서 조건 미충족 시 `showError`가 매번 `aria-live="assertive"`를 세팅하고 `focusElement.focus()`를 호출하여, 8자를 채우기 전까지 한 글자 입력할 때마다 스크린리더가 메시지를 반복 재발화하며 읽던 내용을 끊는 문제 발생 → `aria-live`를 `polite`로 변경하고 메시지 텍스트가 실제로 변경될 때만 갱신하도록 수정, 이미 포커스된 입력창에 매 keystroke마다 재호출되던 `.focus()` 제거
- PR 설명에는 인라인 스타일을 CSS 클래스로 이전했다고 되어 있으나 실제로는 `signup.html`에 `style="position: relative;"`, `style="display: none;"` 등이 여전히 남아있고, `signup.js`에서도 `strengthIndicator.style.color`로 강도 표시 색상을 직접 지정하여 CSS 중앙 관리 취지에 어긋나는 문제 확인 → `.password-input-with-badge`, `.badge-weak/.badge-medium/.badge-strong` 등 클래스를 추가해 `classList` 토글 방식으로 전환
- `ERROR_MESSAGES`에는 `EMAIL_TOO_LONG`, `INVALID_PASSWORD_FORMAT`, `NICKNAME_TOO_SHORT` 등 다양한 에러 코드가 정의되어 있으나, 실제 필드 하단 표시를 담당하는 `errorTarget` 매핑에는 `EMAIL_ALREADY_EXISTS`/`COMMON_PASSWORD`/`NICKNAME_ALREADY_EXISTS` 3개만 등록되어, 프론트 검증을 우회한 서버 응답이 이 외의 코드를 반환할 경우 필드별 인라인 표시 대신 전역 에러박스로 떨어지는 문제 확인 → 코드 접두어(`EMAIL_`/`PASSWORD_`/`NICKNAME_`) 기준으로 대상 필드를 자동 결정하는 헬퍼 함수로 일반화

### 상세 작업 및 문제 해결

**스크린리더 접근성(a11y) 개선**
- `aria-live` 속성을 `polite`로 변경하여 입력 흐름을 방해하지 않도록 수정
- 동일 메시지 재발화 방지 및 매 keystroke마다 호출되던 불필요한 `.focus()` 중복 호출 제거

**인라인 스타일 제거 및 CSS 중앙화**
- HTML/JS에 흩어져 있던 인라인 스타일(`style="..."`, `strengthIndicator.style.color` 등)을 전면 제거
- CSS 클래스 기반(`classList`) 제어로 전환하여 관심사 분리

**백엔드 에러 코드 필드 매핑 동적화**
- 접두어 기반의 `getErrorTarget` 헬퍼 함수 도입
- 신규 에러 코드에 대한 자동 매핑 및 공통 에러 Fallback 구조 구축

### 결과
- 비밀번호 입력 중 스크린리더 재발화 및 포커스 중복 문제 해소로 접근성 개선
- 인라인 스타일 제거 및 CSS 클래스 기반 제어로 스타일 중앙 관리 체계 확립
- 에러 코드 매핑이 접두어 기반으로 자동 처리되어, 정의된 모든 에러 코드에 대해 필드별 인라인 표시가 일관되게 동작

---

## PR 피드백 반영: BE 검증 정책 일치화

### 결론
BE 검증 정책과의 불일치가 확인된 닉네임 공백 처리, 에러 fallback 구분, FE·BE 검증 순서 3건을 모두 BE 명세에 맞게 수정 완료.

### 작업내용
- 닉네임 입력값의 FE `trim()` 처리를 제거하고 원본을 BE로 전달하도록 수정
- 미등록 서버 에러 코드에 대한 fallback 처리를 `NETWORK_ERROR`에서 `INTERNAL_SERVER_ERROR` 분기로 분리
- 이메일 및 닉네임의 FE 유효성 검사 순서를 BE 구현과 동일하게 변경

### 마주한 문제와 해결 방향
- FE에서 닉네임의 앞뒤 공백을 `trim()`으로 제거한 후 BE에 전달하여, 사용자가 실제로 공백을 입력했는지를 BE가 확인할 수 없어 공백 거부 정책이 적용되지 않는 문제 확인 → `nicknameInput.value.trim()` 대신 `nicknameInput.value`로 원본을 전달하여 BE에서 공백 여부를 최종 판단하도록 수정
- `catch`에서 등록되지 않은 오류 코드가 반환되면 실제로는 네트워크 문제가 아님에도 `NETWORK_ERROR`로 fallback되어 "네트워크 연결을 확인해 주세요"라는 잘못된 안내가 표시되는 문제 확인 → 실제 `NETWORK_ERROR`일 때만 네트워크 안내를 사용하고, 그 외 미등록 서버 오류는 `error.message` 또는 `INTERNAL_SERVER_ERROR`로 처리하도록 분기 변경
- 이메일(FE: 길이→형식, BE: 형식→길이)과 닉네임(FE: 형식→길이, BE: 길이→형식)의 검증 순서가 FE와 BE에서 서로 달라, 두 조건을 동시에 위반하는 값 입력 시 FE 화면 검사와 API 직접 호출 시 서로 다른 오류가 반환되는 문제 확인 → PR의 검증 규칙 일치 목적에 맞게 검사 순서도 BE 구현과 동일하게 통일

### 상세 작업 및 문제 해결

**닉네임 공백 검증을 위한 원본 데이터 전달**
- `const nickname = nicknameInput.value.trim();`을 `const nickname = nicknameInput.value;`로 변경
- BE가 공백 포함 여부를 원본 그대로 최종 판단할 수 있도록 FE의 `trim()` 처리 제거

**서버 오류와 네트워크 오류 fallback 분리**
- 기존 `ERROR_MESSAGES[errorCode] || ERROR_MESSAGES.NETWORK_ERROR` 방식에서, 등록된 코드가 없을 경우 `error?.message` 또는 `ERROR_MESSAGES.INTERNAL_SERVER_ERROR`로 대체하도록 수정
- 실제 네트워크 오류와 미등록 서버 오류를 구분하여 사용자에게 정확한 원인 안내

**FE·BE 검증 순서 통일**
- 이메일: 길이 검사 후 형식 검사 순서였던 것을 형식 검사 후 길이 검사 순서로 변경(BE와 동일화)
- 닉네임: 허용 문자 형식 검사 후 길이 검사 순서였던 것을 길이 검사 후 허용 문자 형식 검사 순서로 변경(BE와 동일화)

### 결과
- 닉네임 공백 거부 정책이 BE에서 의도대로 정상 적용됨
- 미등록 서버 오류 발생 시 네트워크 문제로 오인되지 않고 정확한 오류 안내 제공
- 이메일·닉네임 동시 위반 케이스에서도 FE와 BE가 동일한 오류를 반환하도록 일관성 확보

---

## PR 피드백 재검토 반영: 에러 코드 매핑 로직 수정

### 결론
`getErrorTarget` 매핑 로직이 코드 접두어(`startsWith`) 기준으로 동작해 `COMMON_PASSWORD` 등 필드명이 앞에 위치하지 않는 에러 코드가 누락되던 문제를 확인, `includes` 방식으로 전환하여 해결함.

### 작업내용
- `getErrorTarget` 헬퍼의 판별 방식을 `startsWith`에서 `includes`로 변경

### 마주한 문제와 해결 방향
- `getErrorTarget`이 `code.startsWith('PASSWORD_')` 방식으로 동작하여, `PASSWORD_`로 시작하지 않고 `COMMON_`으로 시작하는 `COMMON_PASSWORD`는 조건에 걸리지 않아 비밀번호 칸이 아닌 전역 에러창으로 빠지는 문제 확인. `COMMON_PASSWORD`는 필드별 인라인 에러 기능 도입의 계기가 된 케이스라 특히 문제가 됨. 같은 이유로 `INVALID_EMAIL_FORMAT`, `REQUIRED_NICKNAME`처럼 필드명이 코드 중간/뒤에 위치한 코드들도 동일하게 매핑에서 누락 → `startsWith` 대신 `includes`를 사용해 필드명이 코드 어디에 위치하든 매칭되도록 수정

### 상세 작업 및 문제 해결
- `getErrorTarget` 헬퍼의 판별 로직을 아래와 같이 `includes` 기반으로 변경

```js
// 에러 코드 포함 여부 기반 대상 요소 추출 헬퍼 함수
const getErrorTarget = (code) => {
  if (!code) return null;
  if (code.includes('EMAIL')) return document.getElementById('email');
  if (code.includes('PASSWORD')) return document.getElementById('password');
  if (code.includes('NICKNAME')) return document.getElementById('nickname');
  return null; // 규칙에 맞지 않는 에러는 전역 에러로 Fallback
};
```

- `COMMON_PASSWORD`를 포함해 `EMAIL`, `PASSWORD`, `NICKNAME` 키워드가 코드 어디에 위치하든 해당 필드 하단에 인라인 에러가 정상 표출되도록 매핑 대상 확대
- 키워드가 포함되지 않은 알 수 없는 서버 에러 및 전역 에러(`INTERNAL_SERVER_ERROR` 등)는 기존과 동일하게 폼 하단 전역 에러 박스로 fallback 처리됨을 재확인

### 결과
- `COMMON_PASSWORD` 케이스 재테스트 결과 비밀번호 칸 하단에 인라인 에러 정상 표시 확인
- `INVALID_EMAIL_FORMAT`, `REQUIRED_NICKNAME` 등 필드명 위치와 무관하게 인라인 매핑 정상 동작 확인
- 미등록 키워드 발생 시 기존 전역 에러 박스 fallback 동작이 그대로 유지됨을 확인

---

## PR 피드백 재검토 반영: 닉네임 공백 검사 순서 동기화

### 결론
닉네임 정규식에 공백이 허용되어 FE·BE의 검사 순서 및 에러 메시지가 불일치하던 문제를 확인, 정규식 및 검증 순서를 BE 정책과 동일하게 수정 완료.

### 작업내용
- 닉네임 정규식에서 공백 허용(`\s`)을 제거
- FE 닉네임 검증 순서를 공백 검사 → 길이 검사 → 허용 문자(정규식) 검사 순으로 변경

### 마주한 문제와 해결 방향
- FE 닉네임 정규식(`/^[가-힣a-zA-Z0-9\s]+$/`)에 `\s`가 포함되어 공백이 허용되는 반면, BE는 공백을 허용하지 않고 길이 검사보다 먼저 `INVALID_NICKNAME_FORMAT`으로 처리하여, 공백과 길이를 동시에 위반하는 값(`"a        "`) 입력 시 FE는 `NICKNAME_TOO_LONG`, BE는 `INVALID_NICKNAME_FORMAT`으로 서로 다른 에러를 반환하는 문제 확인 → 정규식에서 `\s`를 제외하고, FE 검증 순서를 공백 검사 → 길이 검사 → 허용 문자 검사 순으로 변경하여 BE 정책과 일치시킴 (닉네임 원본 전달을 위한 `trim()` 미적용은 그대로 유지)

### 상세 작업 및 문제 해결
- 닉네임 정규식에서 `\s`를 제거하여 공백이 포함된 입력이 형식 오류로 처리되도록 수정
- FE 검증 순서를 ① 공백 검사 → ② 길이 검사 → ③ 한글·영문·숫자 허용 문자 검사 순으로 재정렬하여 BE와 동일한 우선순위 적용
- 사용자 원본 입력을 유지하기 위한 `trim()` 미적용 방침은 기존대로 유지

### 결과
- `"a        "`와 같이 공백과 길이를 동시에 위반하는 입력 테스트 시, BE와 동일하게 길이 오류보다 형식 오류(공백 검사)가 우선 감지되어 일관된 에러 메시지 표출 확인

---

## FE 코드베이스 구조 최적화 및 보안 결함 수정

### 결론
프론트엔드 코드베이스 전반의 구조 최적화, 보안 결함(XSS, Open Redirect) 수정, 폼 UX 일관성 확보를 목적으로 순차적인 리팩토링을 진행함.

### 작업내용
- 각 화면 스크립트에 산재된 검색 모달/네비게이션 이벤트 리스너를 `component.js`로 통합
- `home.js`, `product.js`의 중복된 관심상품(북마크) 로컬스토리지 로직을 `component.js` 전역 유틸리티로 추출
- `home.js`, `giftbox.js`, `mypage.js`의 `innerHTML` 기반 데이터 삽입을 `textContent`로 변경하여 XSS 취약점 제거
- `product.js` 내 중복 선언된 `showErrorAndRedirect` 함수 제거
- `product.js`의 `window.productPrice` 전역 변수를 `data-price` dataset 캐싱으로 변경
- `login.js`의 `redirect` 쿼리 파라미터 검증 로직 추가로 Open Redirect 및 XSS 방어
- `login.js`/`login.html`의 브라우저 기본 폼 검증 방식을 `signup.js`의 커스텀 유효성 검사 패턴으로 통합

### 마주한 문제와 해결 방향
- 검색 오버레이 제어 및 하단 네비게이션 이벤트 리스너가 각 화면 스크립트에 개별 구현되어 중복 발생 → `component.js`에서 전역 위임(Delegation) 구조로 일괄 처리
- 관심상품(찜) 로컬스토리지(`saved_products`) 제어 로직이 `home.js`와 `product.js`에 동일하게 중복 구현됨 → `component.js`의 `window.toggleSavedProduct`, `window.isProductSaved` 공통 유틸리티로 통합
- 카드 UI 동적 생성 시 API 응답 데이터(상품명, 브랜드명 등)를 `innerHTML` 백틱 템플릿에 직접 삽입하여 XSS 취약점 존재 → `textContent` 등 DOM API를 사용해 안전하게 데이터 주입하도록 변경
- `product.js` 상·하단에 `showErrorAndRedirect` 함수가 동일하게 2번 중복 선언되어 있음 → 잉여 선언 블록 삭제
- 상품 가격을 `window.productPrice` 전역 변수에 할당하여 전역 스코프 오염 발생 → `.product-detail-card`의 `data-price` 속성에 캐싱하는 방식으로 상태 관리 흐름 변경
- `login.js`에서 쿼리 파라미터 `redirect` 값을 필터링 없이 `location.href`에 직접 할당하여 오픈 리다이렉트 및 XSS 공격에 노출 → 상대 경로 검증 로직을 추가해 방어
- `login.js`/`login.html`이 브라우저 기본 HTML5 폼 에러 표출 방식에 의존하여 `signup.js`와 다른 폼 UX를 제공 → `validateForm`, `showError` 기반 커스텀 유효성 검사 및 인라인 에러 UI로 통합

### 상세 작업 및 문제 해결

**이벤트 리스너 통합**
- 각 화면 스크립트에 산재되어 있던 검색 오버레이 및 하단 네비게이션 이벤트 리스너를 전면 삭제, `component.js`에서 전역 위임 구조로 통합

**관심상품 로직 통합**
- `home.js`, `product.js`의 로컬 스토리지 찜/해제 제어 로직을 `component.js`의 `window.toggleSavedProduct`, `window.isProductSaved`로 추출

**XSS 취약점 제거**
- `home.js`, `giftbox.js`, `mypage.js`에서 카드 UI 생성 시 `innerHTML` 대신 `textContent` 등 DOM API를 사용해 API 응답 데이터를 안전하게 주입

**중복 함수 제거**
- `product.js` 상·하단에 중복 선언되어 있던 `showErrorAndRedirect` 함수 블록 중 하나 삭제

**전역 상태 오염 방지**
- `window.productPrice` 글로벌 변수 할당 방식을 `.product-detail-card`의 `data-price` HTML 속성 캐싱 방식으로 변경

**Open Redirect 및 XSS 방어**
- `login.js`의 `redirect` 쿼리 파라미터에 상대 경로 검증 로직을 추가하여 오픈 리다이렉트 및 XSS 공격 차단

**폼 유효성 검사 UX 통합**
- `login.js`, `login.html`의 브라우저 기본 폼 에러 표출 방식을 제거
- `signup.js`에 적용된 `validateForm`, `showError` 기반 커스텀 유효성 검사 및 인라인 에러 UI 방식으로 통합

### 결과
- 전역 이벤트 위임 및 전역 유틸리티 통합으로 코드 중복 제거 및 유지보수성 향상
- `innerHTML` 기반 XSS 취약점 및 오픈 리다이렉트 취약점 해소로 보안성 강화
- 전역 변수(`window.productPrice`) 사용 제거로 전역 스코프 오염 방지
- 로그인/회원가입 폼의 유효성 검사 및 에러 UX 일관성 확보
- 후속 검토 필요: 각 스크립트 파일의 관심사 분리(화면별 렌더링 로직 vs `component.js`의 전역 UI 제어)가 명확한지 리뷰 요청

---

## PR 피드백 반영: 회귀 복구 및 보안 취약점 차단

### 결론
리팩토링 과정에서 발생한 탭바 휠 스크롤 회귀, 오픈 리다이렉트 방어 우회 취약점, `decodeURIComponent` 예외 누수 3건을 모두 확인하여 수정 완료.

### 작업내용
- `component.js`에 삭제되었던 `.nav-bar` 마우스 휠 가로 스크롤 로직 재추가
- `login.js`의 오픈 리다이렉트 방어 로직을 `new URL()` 기반 origin 비교 방식으로 전환
- `decodeURIComponent` 호출 위치를 내부 `try-catch` 블록으로 이동하여 예외 누수 방지

### 마주한 문제와 해결 방향
- `complete.js`, `giftbox.js`, `giftuse.js`, `home.js`, `order.js`, `product.js`에서 공통 이벤트 모듈화 과정 중 `.nav-bar`의 마우스 휠 가로 스크롤(`wheel` 이벤트 → `scrollLeft` 변환) 로직이 전부 삭제되었으나 `component.js`에 재구현되지 않아, `.nav-bar`의 CSS가 `overflow-x: auto`만 가지고 있는 상태에서는 데스크톱 마우스 휠로 탭바를 넘길 수 없는 회귀 발생 → `component.js`의 초기화 블록에 동일 로직 재추가
- `login.js`의 오픈 리다이렉트 방어 로직(`decodedUrl.startsWith('/') && !decodedUrl.startsWith('//')`)이 `/\evil.com`과 같은 값에서는 `startsWith('/')`는 true, `startsWith('//')`는 false로 검사를 통과하지만, 브라우저가 URL을 열 때 `\`를 `/`로 정규화하면서 실제로는 `//evil.com`, 즉 외부 도메인으로 리다이렉트되는 우회 가능 상태 확인(`new URL('/\\evil.com', 'https://example.com').href`가 `"https://evil.com/"`로 파싱됨을 직접 검증) → `new URL(decodedUrl, location.origin).origin === location.origin` 방식으로 실제 파싱된 origin을 비교하도록 변경
- `decodeURIComponent(redirectTarget)`가 로그인 성공 분기 안 try 블록에 위치하여, `redirect` 값이 malformed(`%`만 있는 경우 등)일 때 로그인 자체는 성공했음에도 catch로 빠져 "일시적인 오류가 발생했습니다" 메시지가 잘못 표시되는 문제 확인 → `decodeURIComponent` 호출부를 URL 검증 로직이 포함된 내부 `try-catch` 블록 안으로 이동

### 상세 작업 및 문제 해결

**상단 탭바 휠 스크롤 회귀 복구**
- `component.js`의 `DOMContentLoaded` 초기화 블록 내에 가로 스크롤 변환(`e.deltaY` → `scrollLeft`) 로직 재추가
- `passive: false` 옵션으로 브라우저 기본 세로 스크롤을 `e.preventDefault()`로 정상 차단
- `.nav-bar`가 존재하는 홈/스토어 등 모든 페이지에서 마우스 휠 가로 넘기기 정상 동작 확인

**오픈 리다이렉트 방어벽 우회 취약점 차단**
- 기존 `startsWith` 및 정규식 기반 검사를 `new URL(url, location.origin)` 파서 기반 검사로 교체
- 브라우저 엔진이 직접 파싱한 최종 `origin` 값이 `window.location.origin`과 완벽히 동일할 때만 이동을 허용하도록 수정
- 정상 경로(`/`, `/product.html?id=1`)는 정상 리다이렉트, 우회 공격(`/\evil.com`, `\\evil.com`)과 XSS 스크립트(`javascript:alert(1)`)는 차단되어 `index.html`로 fallback됨을 테스트로 검증

**decodeURIComponent 예외 누수 처리**
- `decodeURIComponent` 호출부를 URL 검증 로직이 포함된 내부 `try-catch` 블록 안으로 이동
- `?redirect=%` 등 malformed 데이터 주입 시 내부 catch 구문이 `URIError`를 조용히 흡수하고, 실제 로그인은 정상 처리되며 화면은 기본값 `index.html`로 이동함을 테스트로 검증

### 결과
- 데스크톱에서 마우스 휠을 통한 탭바 가로 스크롤 기능 정상 복구
- 오픈 리다이렉트 방어 로직이 origin 비교 기반으로 강화되어 백슬래시 우회 공격 차단 확인
- malformed `redirect` 파라미터 입력 시에도 로그인 자체는 정상 처리되고 사용자에게 잘못된 오류 메시지가 노출되지 않도록 개선