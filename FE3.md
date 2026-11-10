# FE3 — Bio FE 직무 진행 내역

Bio(bio-hyeok)가 FE 레포(`wku-iksan-store-FE`)에서 진행한 작업을 정리한 문서입니다. 기간은 2026-07-22 ~ 2026-11-07이며, 직접 만든 PR 23건(모두 `develop` 머지)과 다른 팀원 PR에 이어서 반영한 작업 1건을 다룹니다.

## 작업 목록

| 머지일 | 주제 | PR |
|---|---|---|
| 07-23 ~ 08-28 | FE 배포 설정 (Docker, CI/CD, Private Registry, Tailscale, healthcheck) | [#4](https://github.com/adapterz/wku-iksan-store-FE/pull/4), [#22](https://github.com/adapterz/wku-iksan-store-FE/pull/22), [#28](https://github.com/adapterz/wku-iksan-store-FE/pull/28), [#43](https://github.com/adapterz/wku-iksan-store-FE/pull/43) |
| 08-21 | 실시간 급상승 선물랭킹 페이지 | [#40](https://github.com/adapterz/wku-iksan-store-FE/pull/40) |
| 09-04 | 상품 상세 상품설명·상세정보 탭 | [#57](https://github.com/adapterz/wku-iksan-store-FE/pull/57) |
| 09-08 ~ 09-09 | 상품설명 이미지 33개 + 스켈레톤/페이드인 | [#71](https://github.com/adapterz/wku-iksan-store-FE/pull/71), [#73](https://github.com/adapterz/wku-iksan-store-FE/pull/73) |
| 09-09 ~ 09-18 | 선물 도착 알림 모달 | [#75](https://github.com/adapterz/wku-iksan-store-FE/pull/75), [#101](https://github.com/adapterz/wku-iksan-store-FE/pull/101) |
| 09-12 | 찜 토글 시 관심 수 즉시 반영 | [#90](https://github.com/adapterz/wku-iksan-store-FE/pull/90) |
| 09-16 ~ 10-01 | 관리자 페이지 실사용 연동 + 신고 목록 혼합 방지 | [#98](https://github.com/adapterz/wku-iksan-store-FE/pull/98), [#118](https://github.com/adapterz/wku-iksan-store-FE/pull/118) |
| 09-22 ~ 10-02 | 장바구니 아이콘 로그인 가드 | [#104](https://github.com/adapterz/wku-iksan-store-FE/pull/104), [#117](https://github.com/adapterz/wku-iksan-store-FE/pull/117) |
| 09-29 | 상품 상세 이미지 예외 처리 | [#111](https://github.com/adapterz/wku-iksan-store-FE/pull/111) |
| 10-28 | 주문 완료 후 뒤로가기 시 주문서로 돌아가는 문제 (#74) | [#119](https://github.com/adapterz/wku-iksan-store-FE/pull/119) |
| 11-02 | 상품 상세 선물후기 리뷰 신고 버튼 | [#120](https://github.com/adapterz/wku-iksan-store-FE/pull/120) |
| 11-04 | 경고 알림 토스트 | [#122](https://github.com/adapterz/wku-iksan-store-FE/pull/122), [#123](https://github.com/adapterz/wku-iksan-store-FE/pull/123) |
| 11-04 | 패널티 정책 화면의 내 경고·제재 내역 | [#124](https://github.com/adapterz/wku-iksan-store-FE/pull/124) |
| 11-06 | 주문 실패 안내 문구 (Miku PR 이어서 반영) | [#126](https://github.com/adapterz/wku-iksan-store-FE/pull/126) |
| 11-07 | 미사용 교환권 취소 및 취소 내역 | [#127](https://github.com/adapterz/wku-iksan-store-FE/pull/127) |
| 11-07 | 교환권 취소·사용 확인을 페이지 내 확인창으로 변경 | [#128](https://github.com/adapterz/wku-iksan-store-FE/pull/128) |

## 용어 정리

문서에 자주 나오는 용어입니다. 처음 읽을 때 참고해 주세요.

### 프로젝트 공통 코드

| 용어 | 설명 |
|---|---|
| `requestJson` | `api.js`의 공통 API 요청 함수. 401(로그인 필요)을 받으면 로그인 안내 토스트와 로그인 화면 이동을 예약하고, 오류 대신 `undefined`를 돌려준다 |
| `silent401` | `requestJson` 옵션. 켜면 401에도 자동 이동하지 않고 오류를 던져, 화면 코드가 직접 처리한다 |
| `navigateToLogin` | 로그인 화면으로 보내는 공통 함수. 히스토리에 로그인 화면이 남지 않도록 기록을 교체하며 이동한다 |
| `isLoggedIn` | `localStorage`에 저장해 두는 로그인 여부 값. 매번 서버에 묻지 않으려고 쓰지만, 서버 확인 전이나 세션 만료 시 실제와 다를 수 있다 |
| `accountGuard` | `component.js`의 계정 확인 객체. 서버(`/api/auth/me`)로 현재 로그인한 계정을 확인하고 기억한다 |
| `owner` | 화면을 그릴 때 잡아 둔 "이 화면의 주인 계정" 정보. 나중에 응답이 왔을 때 계정이 그대로인지 비교하는 기준이 된다 |
| `isCurrent(owner)` | `owner`가 지금도 유효한지 확인한다. 다른 탭에서 다른 계정으로 로그인했거나, 탭에 돌아와 계정을 다시 확인하는 중이면 `false` |
| `ensureAction(owner)` | 요청을 보내기 직전에 서버로 계정을 다시 확인한다. 화면을 그린 계정과 다르면 "로그인 상태가 변경됐어요" 오류(`STALE_ACCOUNT`)를 낸다 |
| `account:ready` | 계정 확인이 끝났을 때 발생하는 이벤트. 탭에 돌아올 때마다 **같은 계정이어도** 다시 발생하므로, 실제로 계정이 바뀌었는지는 userId로 비교해야 한다 |
| `_authCheckSettled` | 페이지를 연 뒤 첫 로그인 확인이 끝났는지 표시하는 값. 끝나기 전에는 로그인 여부를 판단하지 않는다 |
| `showToast` | 화면 아래에 잠깐 뜨는 공통 안내 메시지(토스트) |

### 브라우저 동작

| 용어 | 설명 |
|---|---|
| 레이스 컨디션 | 두 작업의 완료 순서가 매번 달라서, 순서에 따라 결과가 틀어지는 문제. 예: 로그인 확인 응답이 오기 전에 버튼을 누르는 경우 |
| 늦은 응답 무시 | 요청을 여러 번 보냈을 때 먼저 보낸 요청의 응답이 나중에 도착해도 화면에 적용하지 않는 처리. 요청마다 번호(토큰)를 붙여 마지막 요청인지 확인한다 |
| `location.href` / `location.replace` | 둘 다 페이지를 이동한다. `href`는 히스토리에 기록을 **추가**해 뒤로가기로 돌아올 수 있고, `replace`는 현재 기록을 **교체**해 돌아올 수 없다 |
| `history.state` | 히스토리 기록 하나하나에 붙여 둘 수 있는 데이터. 주문서마다 "주문 시도 ID"를 여기에 남겼다 |
| `popstate` | 뒤로가기·앞으로가기로 같은 페이지 안의 기록 사이를 이동할 때 발생하는 이벤트 |
| bfcache | 뒤로가기·앞으로가기 때 브라우저가 이전 페이지를 메모리에서 그대로 꺼내 보여주는 기능. 스크립트가 다시 실행되지 않아 이전 화면 상태가 그대로 남는다 |
| `sessionStorage` | 탭 하나 안에서만 유지되는 저장소. 탭을 닫으면 사라진다 |
| `stopPropagation` | 버튼 클릭이 바깥 요소(카드 전체 등)의 클릭 동작까지 실행하지 않도록 막는 처리 |
| 기본 `confirm()` / `alert()` | 브라우저가 그리는 확인창·알림창. 제목에 사이트 주소가 붙고 모양을 바꿀 수 없다 |

### 이 문서의 작업에서 쓴 용어

| 용어 | 설명 |
|---|---|
| 낙관적 업데이트 | 서버 응답을 기다리지 않고 화면을 먼저 바꾸는 방식. 찜을 누르면 "관심 N"을 바로 ±1 한다 |
| 스켈레톤 | 데이터를 불러오는 동안 실제 내용 자리에 보여주는 회색 자리표시 |
| `has-fallback` | 이미지가 없거나 불러오지 못했을 때 "이미지 준비 중" 대체 표시를 보여주는 CSS 클래스 |
| `Idempotency-Key` | 결제 요청마다 붙이는 고유 키. 같은 키로 다시 요청하면 BE가 같은 주문으로 처리하지만, 새 키로 요청하면 새 주문이 생긴다 |
| 주문 시도 ID | 상품 상세·장바구니에서 주문서로 들어갈 때 만드는 ID. 로그인을 거쳐 주문서가 두 번 열려도 같은 주문 시도로 묶어 "결제 끝남"을 함께 표시한다 |
| 뒤로가기 방지용 기록 | 주문서에서 뒤로가기를 누르면 "나가시겠어요?" 확인창을 띄우기 위해, 히스토리에 하나 더 쌓아 두는 기록 |
| 미안내 / 안내 완료 | 선물 도착·경고를 사용자에게 아직 보여주지 않은 상태와, 보여준 뒤 BE에 알려 다시 안 뜨게 한 상태 |
| 페이지 내 확인창 | 기본 `confirm()` 대신 페이지 안에 직접 그리는 확인창(`confirm-modal.js`) |
| `returnFocusTo` | 페이지 내 확인창이 닫힌 뒤 키보드 포커스를 돌려줄 버튼 |
| A안 / B안 (FE #106) | 장바구니 로그인 가드 해결안. A안은 장바구니 아이콘만 최소 수정, B안은 하단 네비 "마이" 버튼까지 함께 수정. A안으로 진행 |
| 시제품 | 리뷰어가 이슈·PR 코멘트에 올린 화면 예시 이미지. 화면 구성을 여기에 맞췄다 |
| 회귀 테스트 | 고친 문제가 나중에 다시 생기지 않는지 확인하는 자동 테스트(`npm test`) |
| 일부러 망가뜨려 확인 | 핵심 코드를 잠시 지우거나 바꿨을 때 테스트가 실제로 실패하는지 확인하는 방법. 테스트가 문제를 잡아내는지 검증한다 |

---

## FE 배포 설정

### 결론
iwinv 4서버(Nginx/FE/BE/DB) 분리 구조에 맞춰 FE 단독 배포 파일과 CI/CD를 구성하고, 이후 Private Registry·Tailscale 전환과 컨테이너 healthcheck까지 반영함. 서버 쪽 상세 내용은 BE 위키의 [Cloud](https://github.com/adapterz/wku-iksan-store-BE/wiki/Cloud) 문서에 정리되어 있다.

### 작업내용
- [#4](https://github.com/adapterz/wku-iksan-store-FE/pull/4) `Dockerfile`, `docker-compose.yml`, `deploy.sh`, GitHub Actions 배포 워크플로우 추가
- [#22](https://github.com/adapterz/wku-iksan-store-FE/pull/22) 이미지 push/pull 대상을 Docker Hub에서 Private Registry(`registry.iksan.store`)로 전환
- [#28](https://github.com/adapterz/wku-iksan-store-FE/pull/28) 배포 SSH를 Nginx 경유(`proxy_host`)에서 Tailscale 직접 연결로 전환
- [#43](https://github.com/adapterz/wku-iksan-store-FE/pull/43) FE `docker-compose.yml`에 healthcheck 추가

### 상세 작업
- 배포 워크플로우는 처음에 Nginx를 경유(`proxy_host`)해 FE 사설 서버로 SSH 접속하는 방식이었다.
- FE/BE의 SSH를 Tailscale VPN 연결 시에만 허용하도록 격리하면서, GitHub Actions 러너를 `tailscale/github-action`으로 tailnet에 합류시켜 FE 서버의 Tailscale IP로 직접 접속하게 바꿨다.
- 레지스트리 전환 시 `REGISTRY_USERNAME`/`REGISTRY_PASSWORD` Secret을 사용하고 이미지 이름을 `registry.iksan.store/wku-iksan-store-fe:latest`로 바꿨다.

### 결과
- `main` 머지 시 Private Registry 빌드·푸시 → Tailscale 경유 SSH → FE 서버 재배포가 자동으로 진행된다.

---

## 실시간 급상승 선물랭킹 페이지

### 결론
M4 "실시간 급상승 선물랭킹" 페이지(`ranking.html`)를 새로 만들고, 홈 상단 탭의 더미 링크를 연결함.

### 작업내용
- `public/ranking.html`, `public/js/ranking.js` 신규
- `component.js`의 `createProductListLoader`에 `showRank` 옵션 추가, `createProductCard`에 찜 개수 표시
- 홈 상단 탭 "실시간 랭킹"(`href="#"`)을 `ranking.html`로 연결
- 타이틀 오른쪽에 `HH:MM 업데이트` 문구 추가

### 마주한 문제와 해결 방향
- 검색/카테고리/위시리스트에서 이미 쓰는 목록 로더를 새로 만들면 스켈레톤·빈 상태·에러·요청 취소 처리를 다시 구현해야 함 → 기존 `createProductListLoader`에 옵션만 추가해 재사용
- 순위 배지와 찜 개수가 기존 화면 카드에 영향을 주면 안 됨 → `showRank` 옵션을 켠 경우, 응답에 `wishlistCount`가 있는 경우에만 표시하도록 분기
- 랭킹 API가 요청마다 실시간으로 계산돼 사용자마다 결과가 다르게 보일 수 있음을 발견 → BE에 랭킹 캐싱(`updatedAt` 포함)을 요청하는 문서를 전달

### 상세 작업 및 문제 해결
- `GET /api/products/ranking`(찜 개수 기준 상위 상품, BE에서 정렬과 `rank`를 매김)을 그대로 사용
- `showRank`가 켜지면 응답의 `rank` 값으로 카드에 순위 배지를 표시. 기존 호출부는 옵션을 지정하지 않으므로 동작 변화가 없음
- 업데이트 시각 문구는 카드가 정상적으로 그려졌을 때만 노출하고, 빈 목록·에러 상태에서는 숨김
- `.page-search`/`.page-wishlist`에 적용되던 레이아웃 규칙에 `.page-ranking` 추가

### 결과
- 홈 상단 탭에서 랭킹 페이지로 이동해 순위 배지·찜 개수·업데이트 시각이 표시됨

---

## 상품 상세 상품설명·상세정보 탭

### 결론
탭 UI만 있고 클릭해도 동작하지 않던 상품 상세의 상품설명/선물후기/상세정보 탭을 실제로 전환되도록 구현함 (이슈 #53).

### 작업내용
- `product.html`: 탭별 콘텐츠 패널 추가
- `product.js`: `initProductTabs()`로 탭 전환, 상세정보 필드를 실제 API 응답 필드로 교체
- 상품정보/사용방법 박스를 교환권 기준 문구로 수정

### 마주한 문제와 해결 방향
- 존재하지 않는 엘리먼트(`#product-usage`)와 잘못된 필드명(`product.usageInfo`)을 참조하고 있어 값이 표시되지 않음 → 실제 응답 필드(`description`, `validPeriod`, `usageMethod`, `exchangeLocation`, `caution`)로 교체
- seed 데이터 대부분이 비어 있어 빈 칸이 그대로 노출됨 → 값이 없는 필드는 `-`로 표시

### 결과
- 탭 전환, 필드별 값·빈 값 처리를 로컬 FE+BE로 확인. 선물후기 탭은 이후 리뷰 기능(다른 팀원 작업)과 리뷰 신고([#120](https://github.com/adapterz/wku-iksan-store-FE/pull/120))로 이어짐

---

## 상품설명 이미지 33개 + 스켈레톤/페이드인

### 결론
33개 상품 전체의 상품설명 이미지를 webp로 변환해 추가하고, 로딩 중 스켈레톤과 페이드인을 적용함.

### 작업내용
- [#71](https://github.com/adapterz/wku-iksan-store-FE/pull/71) 1차 22개 + 스켈레톤/페이드인 렌더링
- [#73](https://github.com/adapterz/wku-iksan-store-FE/pull/73) 2차 11개 (코드 변경 없이 이미지만 추가)

### 마주한 문제와 해결 방향
- 원본 JPG가 장당 3~5MB이고 파일명이 한글 → `sharp`로 800×800, quality 78 webp로 변환하고 `description_<영어slug>.webp` 규칙으로 저장. 용량이 16~69KB로 줄어듦
- 이미지가 늦게 뜨면서 아래 내용이 밀리는 레이아웃 시프트 → wrapper에 `aspect-ratio`로 자리를 먼저 잡음
- 캐시된 상품 데이터로 다른 상품을 다시 그릴 때 이전 상품의 로딩 상태가 남음 → 재렌더링할 때마다 `skeleton`/`loaded` 클래스를 초기화

### 상세 작업 및 문제 해결
- 이미지를 `.skeleton` wrapper로 감싸고 `onload`/`onerror` 핸들러 추가 (다른 상품 카드 이미지와 같은 패턴)
- img는 `opacity: 0`에서 로드 완료 시 `1`로 0.3초 페이드인
- 이미지가 없을 때는 wrapper의 `hidden`을 토글

### 결과
- 스켈레톤 → 이미지 로드 → 페이드인 순서로 부드럽게 표시됨

---

## 선물 도착 알림 모달

### 결론
로그인 사용자에게 새로 도착한 선물을 모달로 안내하고, 모달 안에서 보낸 사람·상품명·메시지까지 바로 확인할 수 있게 함.

### 작업내용
- [#75](https://github.com/adapterz/wku-iksan-store-FE/pull/75) 모달 UI와 트리거. BE 이슈 #101의 확정 계약(`GET /api/gifts/unnotified` → `{count, giftIds}`, `PATCH /api/gifts/notify`)을 기준으로 BE보다 먼저 구현
- [#101](https://github.com/adapterz/wku-iksan-store-FE/pull/101) 이슈 #100: 모달에서 선물 목록과 메시지를 바로 확인

### 마주한 문제와 해결 방향
- 모달이 열려 있는 사이 새 선물이 도착하면 그 선물까지 함께 확인 처리될 수 있음 → 조회 시 받은 `giftIds`만 보관(`pendingGiftArrivalIds`)했다가 확인 요청에 그대로 사용
- **리뷰 지적(Switchh2)**: 공통 `requestJson`은 401이면 예외 대신 `undefined`를 반환하므로, 세션이 만료된 상태에서 확인을 누르면 BE는 거부했는데 FE는 성공으로 판단함 → 응답이 없으면 실패로 보고 대상 ID를 유지한 채 로그인 안내로 연결 (`93bd61f`)
- `/api/gifts/unnotified`는 개수와 ID만 내려줌 → BE 추가 작업 없이 기존 상세 API(`GET /api/gifts/:id`)를 giftId별로 병렬 조회해 목록을 채움. 일부 조회가 실패하면 해당 항목에 안내 표시 (`ca99d0f`)

### 상세 작업 및 문제 해결
- 검색 오버레이와 같은 방식(`insertAdjacentHTML`)으로 동적 삽입, 화면 중앙 팝업 + 배경 딤
- 메시지는 기본 2줄로 접고, 실제로 잘린 경우에만(`scrollHeight` 실측) "더보기" 버튼으로 카드 안에서 펼침
- 목록 영역만 내부 스크롤, 확인/선물함으로 가기 버튼은 하단 고정(`max-height: 80vh`). 3개 이상이면 마지막 카드가 살짝 잘려 보이게 해 "더 있다"는 힌트를 줌
- 메시지 줄바꿈은 `white-space: pre-line`, 닉네임과 메시지는 이스케이프 처리
- 확인 처리에 실패하면 모달을 유지하고 재시도할 수 있게 함

### 결과
- 로그인 후 미확인 선물 개수만큼 안내되고, 확인 시 안내된 선물만 확인 처리됨 (BE PR #106과 연동 확인)

---

## 찜 토글 시 관심 수 즉시 반영

### 결론
찜 버튼을 누르면 카드의 "관심 N"이 새로고침 없이 바로 바뀌고, 같은 상품이 여러 카드로 보이는 경우에도 함께 갱신되게 함.

### 작업내용
- 실제 `wishlistCount`를 받은 카드에만 `data-count`/`data-has-count` 표시
- 기존 `saved-products-updated` 전역 이벤트를 재사용해 같은 `productId`의 모든 카드 관심 수를 ±1

### 마주한 문제와 해결 방향
- 서버 값은 바로 바뀌지만 카드 텍스트는 목록을 다시 조회할 때까지 그대로 남음 → 낙관적(optimistic) 업데이트
- 검색/카테고리 카드는 값이 없어 "관심 0"으로만 표시되는데, 이 카드까지 숫자가 바뀌면 틀린 값이 됨 → 실제 값을 받은 카드만 대상
- 카드 재렌더링 시 증감값이 초기화되지 않거나 연속 클릭이 중복 반영되는 문제, 홈 화면 페이지네이션을 왕복하면 원본 데이터와 어긋나는 문제 → 재렌더링 초기화·원본 데이터 보정 (`08c9de9`, `e2a1ef5`)

### 결과
- 홈에서 같은 상품이 두 목록에 동시에 떠 있어도 양쪽 숫자가 함께 바뀌고, 0 밑으로 내려가지 않음
- 다른 사용자의 찜은 홈 화면 5분 브라우저 캐시가 끝나야 반영됨 (기존 캐싱 정책, 범위 밖)

---

## 관리자 페이지 실사용 연동

### 결론
`-sample` 프로토타입이던 관리자 화면을 정식 페이지로 전환하고 BE API와 연결함. 이후 리뷰에서 나온 신고 목록 혼합 문제를 후속 PR로 해결함.

### 작업내용
- [#98](https://github.com/adapterz/wku-iksan-store-FE/pull/98)
  - 마이페이지에 관리자 진입점 추가 (`role === 'admin'`에만 노출)
  - `admin-dashboard`/`admin-products`/`admin-reports`/`admin-sanctions` 정식 페이지로 전환
  - 관리자 승격/강등, 신고 모더레이션 화면, 닉네임 기반 회원 조회
  - 상품/카테고리 수정 폼을 해당 항목 바로 아래에서 열고, 등록 버튼을 상단으로 이동, 마이페이지 돌아가기 버튼
- [#118](https://github.com/adapterz/wku-iksan-store-FE/pull/118) 신고 필터 전환 중 "더 보기" 목록 혼합 방지 (BE 이슈 #138 7번)

### 마주한 문제와 해결 방향
- 신고 응답에 작성자 ID가 없어 "작성자 제재하기"를 만들 수 없음 → BE가 `authorId`를 내려주면 코드 수정 없이 버튼이 활성화되도록 설계
- **리뷰 지적 1(Switchh2)**: 회원을 다시 검색할 때 닉네임은 새 회원으로 먼저 바뀌고 실제 대상 ID는 이력 조회 후에 바뀌어, 그 사이 역할 변경을 누르면 B의 닉네임으로 A의 역할이 바뀔 수 있음 → 조회가 모두 끝난 뒤에 대상을 한 번에 바꾸고, 늦은 응답은 무시 (`7d1fa7b`)
- **리뷰 지적 2**: 신고 목록이 50건을 넘으면 누락 → "더 보기"로 전부 조회
- **후속(#118)**: 필터를 바꾼 직후 "더 보기"를 누르면 `statusFilter`는 새 값인데 `currentPage`는 이전 필터 값이라, 이전 목록 뒤에 새 필터의 2페이지가 붙음

### 상세 작업 및 문제 해결
#118에서는 페이지 정보가 어느 필터의 결과인지 따로 기록하고, 오래된 응답은 토큰으로 버렸다.

```js
// public/js/admin-reports.js
let loadedFilter = null;   // currentPage/totalPages가 실제로 어느 필터의 결과인지
let requestToken = 0;

// "더 보기"는 지금 필터의 결과가 도착했고 다음 페이지가 있을 때만 사용 가능
const ready = loadedFilter === statusFilter && currentPage < totalPages;

// 응답 적용 전: 취소됐거나 더 새 요청이 있으면 버린다
const myToken = ++requestToken;
if (controller.signal.aborted || myToken !== requestToken) return;
```

- 필터를 바꾸면 `loadedFilter`를 비워 "더 보기"를 즉시 숨김
- `isLoadingMore`로 연속 클릭 방지, 추가 조회 실패 시 기존 목록을 유지해 같은 페이지를 재시도
- 검증 중 발견: 1페이지 조회 실패 문구가 재시도 성공 후에도 남던 기존 문제를 함께 수정

### 결과
- 관리자 5개 화면(대시보드/문의/상품·카테고리/신고/제재) 실사용 동작 확인
- 응답 순서를 300/50/150ms로 뒤섞어도 마지막으로 고른 필터 결과만 표시됨

---

## 장바구니 아이콘 로그인 가드

### 결론
비로그인 상태에서 헤더의 장바구니 아이콘을 누르면 장바구니 화면까지 가지 않고 안내 후 로그인으로 이동하게 하고, 최초 인증 확인 전 클릭 시 로그인 사용자를 비로그인으로 오판하는 문제까지 해결함 (이슈 #106).

### 작업내용
- [#104](https://github.com/adapterz/wku-iksan-store-FE/pull/104) 위임 클릭 리스너 하나로 헤더 3곳(index/mypage 정적 헤더 + 서브헤더)의 장바구니 아이콘 처리
- [#117](https://github.com/adapterz/wku-iksan-store-FE/pull/117) 레이스 컨디션 해결 (A안) + 회귀 테스트

### 마주한 문제와 해결 방향
- **리뷰 지적(Aon, #104)**: 로그인 여부 캐시(`isLoggedIn`)는 `/api/auth/me` 응답 후 비동기로 채워지므로, 페이지 진입 직후 클릭하면 로그인 사용자를 비로그인으로 오판해 로그인 화면으로 보냄
- Ctrl+클릭·휠클릭으로 새 탭을 열려는 경우도 현재 탭에서 안내가 뜸 → 새 탭/새 창 클릭은 가로채지 않음 (`d86cd00`)
- 해결안 비교: A안(장바구니 가드만 최소 수정) / B안(하단 네비 "마이"까지 확장) → 범위가 작고 안전망이 있는 A안 채택
- **리뷰 지적(Aon, #117)**: "성공/실패 무관하게 표시"라는 주석이 실제 동작(확인 성공 시에만 표시)과 다름 → 주석을 실제 동작에 맞게 정정하고(`cfbb6f1`), 시나리오 회귀 테스트 추가(`ab35b5e`)

### 상세 작업 및 문제 해결
최초 인증 확인이 끝났는지를 `window._authCheckSettled`로 표시하고, 그 전에는 가드가 판단하지 않고 기본 이동을 그대로 둔다. 진짜 비로그인이어도 `cart.html` 자체의 "로그인이 필요해요" 안내가 안전망으로 남는다.

```js
// public/js/component.js
document.addEventListener('click', event => {
    const link = event.target.closest('a.header-icon[href="cart.html"]');
    if (!link || !window._authCheckSettled || localStorage.getItem('isLoggedIn') === 'true') return;
    // 새 탭/새 창으로 열려는 클릭은 가로채지 않는다
    if (event.button !== 0 || event.ctrlKey || event.metaKey || event.shiftKey) return;

    event.preventDefault();
    window.showToast('로그인이 필요한 서비스입니다.');
    setTimeout(() => navigateToLogin('cart.html'), UNAUTHORIZED_REDIRECT_DELAY_MS);
});
```

- 새 API·CSS 없이 기존 `api.js`의 토스트/리다이렉트 유틸만 재사용, HTML 파일은 수정하지 않음
- 같은 방식은 이후 다른 팀원 작업(Miku, Aon)에서 찜 탭·선물함 아이콘 가드에도 적용됨

### 결과
- 최초 확인 전(BE를 잠깐 내려 재현): 가드 미개입, 바로 장바구니 진입
- 확인 완료 + 비로그인: 토스트 후 로그인 이동 / 확인 완료 + 로그인: 바로 장바구니 진입
- 자동 테스트 125건 통과

---

## 상품 상세 이미지 예외 처리

### 결론
상품 상세의 썸네일·설명 이미지가 없거나 불러오지 못할 때 깨진 이미지 대신 대체 표시를 보여줌 (BE 이슈 #138 "이미지 예외 처리 보완").

### 작업내용
- 썸네일: URL 없음·로드 실패 시 브랜드 목록(`brand.js`)과 같은 `has-fallback` 패턴으로 "이미지 준비 중" 표시
- 설명 이미지: URL 없음·로드 실패 시 이미지 영역을 숨기고 설명 텍스트는 그대로 노출
- 변경 범위는 `product.js`/`product.html`/`style.css`로 한정, BE/API/DB 변경 없음

### 마주한 문제와 해결 방향
- URL이 없으면 `src="null"`로 깨진 이미지가 뜸 → 대체 표시
- **리뷰 중 자체 발견**: `onerror`를 새로 달자 초기 마크업의 `src=""`가 즉시 `onerror`를 일으켜, 데이터가 오기 전에도 대체 표시가 스켈레톤과 함께 잠깐 보임 → 두 이미지 모두 초기 `src=""`를 제거해 실제 URL이 채워지기 전에는 요청 자체가 없게 함
- 설명 이미지가 없을 때 빈 스켈레톤 영역이 남음 → 영역 제거 (`03844b1`)

### 결과
- URL 없음 / 로드 실패 / 정상 URL 3가지를 로컬 DB 값을 바꿔 확인 (테스트 후 seed 값으로 복구)
- 대체 표시는 순수 CSS라 오류 처리가 반복될 가능성이 없음

---

## 주문 완료 후 뒤로가기 시 주문서로 돌아가는 문제 (#74)

### 결론
결제 완료 화면에서 뒤로가기를 누르면 방금 결제한 주문서로 돌아가, 다시 결제하면 같은 주문이 한 번 더 생길 수 있던 문제를 해결함.

### 작업내용
- 결제 성공 시 `location.replace`로 완료 화면에 이동
- "결제 끝남"을 **주문 시도 단위 ID**로 `sessionStorage`에 표시하고, 완료된 주문서에 다시 들어오면 주문서를 그리지 않고 진입 화면으로 이동
- 회귀 테스트 10건 추가 (`tests/order-recovery.test.cjs`에 history·`location.replace` 모형 추가)

### 마주한 문제와 해결 방향
- 결제 성공 후 `location.href`로 이동해 주문서가 히스토리에 남음. 성공 시 결제 대기 정보를 지우기 때문에 새로 불러온 주문서에서 "결제하기"를 누르면 새 `Idempotency-Key`로 같은 주문이 생성될 수 있었음 (bfcache 복원 시에는 "결제 진행 중..."에서 멈춘 화면)
- 같은 상품을 **새로** 주문하는 경우는 막으면 안 됨 → ID를 URL이 아니라 히스토리 항목(`history.state`)과 주문 시도에 붙임
- **리뷰 지적**: 로그인을 거쳐 결제하면 로그인 전 주문서①과 로그인 후 주문서②가 히스토리에 둘 다 남는데, 기록 하나하나에 완료를 표시해 주문서①이 그대로 보임 → 완료 표시를 "주문 시도" 단위로 변경 (`a4b4742`)
- 수정 중 추가 발견 1: 결제 응답이 끊긴 주문을 다른 상품 주문서에서 "다시 확인"으로 완료하면, 원래 주문서는 완료로 표시되지 않음 → 결제 대기 정보에 주문 시도 ID를 함께 저장해 둘 다 완료로 표시 (`633d26f`)
- 수정 중 추가 발견 2: 주문서에서 링크로 나갔다 돌아온 "뒤로가기 방지용 기록"에서 한 칸만 물러나면 빈 화면에 멈춤 → 방지용 기록이면 두 칸 물러남 (`e859e89`)

### 상세 작업 및 문제 해결

```js
// public/js/order.js (요약)
// 상품 상세/장바구니가 주문서로 보낼 때 주문 시도 ID를 sessionStorage(orderEntryFlow)에 남기고,
// 같은 대상의 주문서는 열릴 때마다 그 ID를 이어받아 history.state에 기록한다.
history.replaceState({ ...entryState, orderFlowId, orderEntryFromPage: cameFromEntryPage }, '', location.href);

// 완료된 주문 시도에 다시 들어오면 주문서를 그리지 않고 떠난다.
if (isCompletedOrderEntry()) {
  leaveCompletedOrderEntry();
  return;
}

function leaveCompletedOrderEntry() {
  if (cameFromEntryPage) {
    // 진입 화면 기록을 재사용. 방지용 기록 위라면 두 칸 물러난다.
    history.go(history.state && history.state.orderBackGuard ? -2 : -1);
  } else {
    // 주소로 직접 들어온 경우: 상품 상세(묶음 주문은 장바구니)로 교체
    location.replace(isBundle ? 'cart.html' : `product.html?id=${encodeURIComponent(productId)}`);
  }
}
```

- 기존 `history.state` 값(#105의 `firstSiteEntry` 등)은 펼쳐서 유지
- 새로 불러오기 / bfcache 복원(`pageshow`) / `popstate` 모두 같은 판단을 거치며, 이동은 한 번만 일어나게 함

### 결과
- 상품 상세 → 주문 → 완료 → 뒤로가기: 상품 상세 → 한 번 더 누르면 홈
- 장바구니 묶음 주문, 주소 직접 진입, 로그인 경유 결제 모두 완료된 주문서를 건너뜀
- 같은 상품 재주문은 정상 표시, 주문 번호가 연속으로 생성되어 중복 주문 없음
- 자동 테스트 170건 통과 (완료 확인 코드를 제거하면 신규 테스트가 실패하는 것까지 확인)

---

## 상품 상세 선물후기 리뷰 신고 버튼

### 결론
BE #146의 "BE는 있는데 화면이 없는 기능" 중 리뷰 신고를 구현함. 관리자 신고 처리 화면은 있었지만 사용자가 신고할 입구가 없었음.

### 작업내용
- 다른 사람 후기 카드에 "신고" 버튼 (내 후기 `isMine`에는 미표시)
- 신고 창: 후기 미리보기, 사유 입력(1~500자, 글자 수 표시), 취소/신고하기
- 접수 시 토스트 후 버튼을 "신고함"(비활성)으로 변경, 이미 신고한 후기(409 `REPORT_ALREADY_EXISTS`)는 안내 후 같은 처리
- 본인 후기 신고 오류(`CANNOT_REPORT_OWN_REVIEW`, BE #152) 안내 문구 추가 (`c5e685e`)

### 마주한 문제와 해결 방향
- 비로그인 상태에서 사유를 다 쓰고 제출하면 입력이 사라짐 → 신고 창을 열기 **전**에 로그인 안내 후 이동, 로그인 후 상품 페이지로 복귀
- 상품 상세에는 하단 네비가 없어 `localStorage.isLoggedIn`이 갱신되지 않음 → `accountGuard`의 서버 확인 결과로 판단
- 다른 탭에서 계정을 바꾸고 돌아오면 이전 계정 기준 버튼이 남아 새 계정이 자기 후기를 신고할 수 있음 → 계정이 **실제로 바뀐 경우에만** 후기 목록을 다시 불러오고, 열린 신고 창은 닫음. `account:ready`는 탭 복귀마다 같은 계정으로도 발생하므로 userId를 비교 (`ebf9957`)
- 로그인 이동이 `location.href`라 #105의 규칙 테스트("로그인 페이지를 location.href로 push하지 않는다")에 걸림 → `navigateToLogin`으로 통일 (#122에서 함께 반영)

### 결과
- 내 후기/다른 사람 후기 구분, 접수·중복 신고·취소·로그아웃 상태·계정 전환을 테스트 계정 3개로 확인
- 관리자 > 신고 탭에서 접수된 신고가 "대기중"으로 표시됨

---

## 경고 알림 토스트

### 결론
관리자가 경고를 줘도 사용자가 알 방법이 없던 문제를, FE #97에서 정한 "경고 후 1회 토스트 안내"로 해결함.

### 작업내용
- [#122](https://github.com/adapterz/wku-iksan-store-FE/pull/122) 로그인 사용자의 `account:ready`에서 `GET /api/users/me/sanctions/unnotified` 조회 → 3.5초 토스트 → 표시가 끝난 뒤 `PATCH /api/users/me/sanctions/notify`로 완료 처리. 자동 테스트 15건 신규(`tests/sanction-warning.test.cjs`)
- [#123](https://github.com/adapterz/wku-iksan-store-FE/pull/123) 리뷰 보완: 다른 토스트에 덮이면 재안내, 모바일 토스트 폭 개선

### 마주한 문제와 해결 방향
- 표시 도중 화면을 떠나면 사용자가 못 봤는데도 완료 처리될 수 있음 → 완료 처리를 표시가 **끝난 뒤**에 보내고, 숨겨진 탭에서는 띄우지 않으며, 표시 중 탭을 벗어나면 완료 처리하지 않음 (`f688b8d`)
- 조회·표시 중 계정이 바뀌면 이전 계정의 경고가 새 계정 화면에 뜨거나 완료 처리될 수 있음 → 끝난 뒤 현재 계정 기준으로 다시 확인하고, 이전 계정의 경고는 완료 처리하지 않음
- **리뷰 지적(Aon)**: 경고 토스트가 떠 있는 동안 장바구니 담기 등 다른 토스트가 덮어도 완료 처리됨 → 완료 직전에 토스트 문구가 그대로인지 확인하고, 바뀌었으면 미안내로 남김
- **리뷰 지적(Aon)**: 공통 토스트의 `left: 50%` 때문에 쓸 수 있는 폭이 화면 절반으로 줄어 문구가 여러 줄로 깨짐 → `api.js` 토스트에 `width: max-content` 추가 (모든 공통 토스트에 적용). 375px에서 폭 약 187px → 343px
- **리뷰 지적(Aon)**: 경고 사유를 사용자가 볼 곳이 없음 → 다음 절의 [#124](https://github.com/adapterz/wku-iksan-store-FE/pull/124)로 해결

### 상세 작업 및 문제 해결

```js
// public/js/component.js (요약)
const SANCTION_WARNING_TOAST_MS = 3500;
const SANCTION_WARNING_MESSAGE = '경고가 등록되었어요. 마이페이지의 패널티 정책을 확인해주세요.';

sanctionToastInterrupted = false;
window.showToast(SANCTION_WARNING_MESSAGE, SANCTION_WARNING_TOAST_MS);
await new Promise(resolve => setTimeout(resolve, SANCTION_WARNING_TOAST_MS));
// 표시 중 탭을 벗어났거나, 계정이 바뀌었거나, 다른 토스트가 덮었으면
// 끝까지 봤다고 볼 수 없으므로 완료 처리하지 않는다. 미안내로 남아 다시 안내된다.
if (sanctionToastInterrupted
    || (window.accountGuard.currentUser()?.userId ?? null) !== owner.userId
    || document.getElementById('global-toast')?.textContent !== SANCTION_WARNING_MESSAGE) return;

await requestJson('/api/users/me/sanctions/notify', {
    method: 'PATCH',
    body: { sanctionIds },
    silent401: true
});
```

### 결과
- 완료 후 새로고침 시 다시 뜨지 않고, 표시 중 다른 화면으로 이동하면 다음 화면에서 다시 안내됨
- 해제된 경고도 안내되고(BE 정책), 정지는 안내하지 않음(BE가 경고만 반환)

---

## 패널티 정책 화면의 내 경고·제재 내역

### 결론
경고 토스트가 "패널티 정책을 확인하라"고 안내하지만 정책 화면에 본인 경고 사유가 없던 공백을, 마이페이지 → 패널티 정책 화면 맨 위의 **내 경고·제재 내역**으로 해결함. BE 변경 없이 기존 `GET /api/users/me/sanctions`만 사용.

### 작업내용
- `public/js/my-sanctions.js` 신규, `mypage.html`, `style.css`
- 자동 테스트 15건 신규 (`tests/my-sanctions.test.cjs`)
- 화면 구성을 #122 리뷰의 시제품 이미지에 맞춤 (`3518b7b`)

| 상태 | 배지 | 기간 |
|---|---|---|
| 경고 | 경고 (노랑) | 없음 |
| 진행 중인 정지 | 정지 (분홍) | `기간: YYYY.MM.DD까지` |
| 기간이 끝난 정지 | 정지 종료 (회색) | `기간: YYYY.MM.DD까지` |
| 해제된 건 | 정지·해제됨, 경고·해제됨 (회색) | 숨김 |

### 마주한 문제와 해결 방향
- BE는 기간이 끝난 정지도 상태를 `active`로 둠 → 종료 시각을 비교해 "정지 종료"로 구분
- 사유에 HTML이 들어갈 수 있음 → `textContent`로만 표시
- 내역을 열어 둔 채 계정이 바뀌면 이전 계정 내역이 남음 → 지우고 새 계정으로 다시 조회. 같은 계정 탭 복귀는 재조회하지 않음
- 시제품은 조회 실패 시 닫았다가 다시 열도록 안내 → "다시 시도" 버튼으로 바로 복구할 수 있게 변경

### 결과
- 경고·진행 중 정지·종료된 정지·해제된 정지 표시, HTML 사유, 조회 실패 후 재시도, 빈 내역, 계정 전환·로그아웃을 375px 브라우저와 자동 테스트로 확인 (리뷰어가 1024px 데스크톱 폭도 확인)

---

## 주문 실패 안내 문구 (Miku PR 이어서 반영)

### 결론
Miku의 [#126](https://github.com/adapterz/wku-iksan-store-FE/pull/126)(주문 실패 시 "API 요청에 실패했습니다."만 뜨던 문제) 리뷰에서 Aon이 요청한 문구 수정을 이어받아 반영함 (`ab9e142`).

### 작업내용
- `order.js`의 `ORDER_ERROR_LABELS` 중 문구 3개를 사용자가 주문 화면에서 바로 따를 수 있는 안내로 수정

### 결과
- 문구 수정 후 전체 테스트 통과. 기능 구현과 테스트 보강은 Miku 작업

---

## 미사용 교환권 취소 및 취소 내역

### 결론
BE #153(설계)·#154(구현)의 수신자 미사용 교환권 취소를 FE에 연동함. 화면은 #153의 Aon 시제품 기준.

### 작업내용
- 선물함 미사용 카드에 "취소" 버튼 → 확인 → `PATCH /api/gifts/:id/cancel` → "교환권이 취소되었습니다." 토스트 → 목록 갱신
- 선물함에 **취소됨** 탭 추가 (`GET /api/gifts?status=cancelled`, `?tab=cancelled`로 바로 진입), 썸네일에 "취소됨" 표시와 취소일
- 사용 화면(`giftuse.js`): 취소된 교환권은 바코드·사용 버튼 대신 안내, 사용 요청이 `409 GIFT_CANCELLED`면 안내로 전환
- 바코드가 없을 때 **임의의 바코드 값을 보여주던 처리를 제거** (DB `barcode`가 `NOT NULL`이라 기존 교환권에는 영향 없음)
- 자동 테스트 신규(`tests/gift-cancel.test.cjs`)

### 마주한 문제와 해결 방향
- 취소 버튼을 누르면 카드 전체에 걸린 사용 화면 이동이 함께 실행됨 → `stopPropagation`
- 처리 중 연속 클릭 → 버튼을 잠가 중복 요청 방지
- 이미 사용됨·취소 불가·없는 교환권 → 안내 후 목록 재조회. 일시 실패 → 안내만 하고 카드 유지
- 요청 전 계정 확인에서 계정 변경이 감지되면 일반 실패 문구로 덮이던 문제 → 계정 확인 안내를 그대로 표시 (`755d3bc`)
- **리뷰 지적(Switchh2)**: 요청을 보낸 뒤 계정이 바뀌면, A의 취소 응답이 B 화면에 "취소되었습니다" 토스트로 보임 → 응답 후 `isCurrent(owner)`로 다시 확인해 이전 계정의 성공·실패 응답을 모두 버림 (`a854c53`)
- **리뷰 지적(Switchh2)**: 취소일 테스트가 UTC 자정 데이터를 한국 날짜로 고정 검사해 다른 시간대에서 실패 → 화면은 사용일·받은일과 같이 현지 날짜로 두고, 테스트 기대값을 현지 날짜로 계산
- 리뷰어(Jang Wonyoung)가 머지 전에 "계정 전환 뒤 도착한 이전 계정의 401이 로그인 이동을 예약하지 않도록" 직접 보완 커밋 추가 (`16d51ae`)

### 상세 작업 및 문제 해결

```js
// public/js/giftbox.js (요약)
let sent = false;
try {
  await guard.ensureAction(owner);   // 요청 전 계정 확인
  sent = true;
  const result = await requestJson(`/api/gifts/${gift.giftId}/cancel`, { method: 'PATCH', silent401: true });
  // 응답을 기다리는 사이 계정이 바뀌었으면 이전 계정의 결과를 보여주지 않는다
  if (!guard.isCurrent(owner)) return;
  if (!result) return;
  window.showToast('교환권이 취소되었습니다.');
  loadGifts(currentStatus);
} catch (error) {
  if (sent && !guard.isCurrent(owner)) return; // 실패 응답도 같은 이유로 버린다
  // ... 오류별 안내
}
```

- 배포 순서: 운영 DB 마이그레이션(`gifts.cancelled_at`) → BE #154 → 이 FE. FE가 먼저 나가면 취소됨 탭이 400을 받고 취소 버튼이 실패함

### 결과
- 로컬 FE + BE(#154) + DB로 받은 선물 취소, 본인 구매 확인창, 취소됨 탭, 취소 건 사용 화면, 다른 곳에서 먼저 취소 후 사용(409), 마이페이지 개수를 확인
- 시간대 4곳(미국 서부·한국·UTC+14·UTC)에서 전체 테스트 통과

---

## 교환권 취소·사용 확인을 페이지 내 확인창으로 변경

### 결론
#127 머지 후 리뷰에서 "취소 확인창에 사이트 주소가 표시된다"는 지적을 받아, 브라우저 기본 `confirm()`을 **페이지 내 확인창**으로 바꿈. 같은 흐름인 교환권 사용 확인창도 함께 바꿈.

### 작업내용
- `public/js/confirm-modal.js` 신규 — `showConfirmModal({ title, message, confirmText, cancelText, returnFocusTo })` → 확인이면 `true`
- 모양은 선물함의 리뷰 삭제 확인창(`.review-modal`, `.review-confirm-body`)을 재사용, 문구는 기존과 동일
- `giftbox.js`/`giftuse.js`의 `confirm()` 교체, 자동 테스트 신규(`tests/confirm-modal.test.cjs`)

| 화면 | 제목 | 버튼 |
|---|---|---|
| 선물함 취소 | 이 교환권을 취소할까요? | 닫기 / 취소하기 |
| 사용 화면 | 선물을 사용하시겠습니까? | 닫기 / 사용하기 |

### 마주한 문제와 해결 방향
- 기본 확인창은 코드를 멈추고 기다리지만 페이지 내 확인창은 그렇지 않음 → 결과를 Promise로 받고, 열려 있는 동안 버튼을 잠가 확인창이 겹쳐 열리지 않게 함
- 기본 확인창은 화면을 막고 있어서 없던 문제: 확인창이 열린 채 계정이 바뀌면 B 화면에 A의 확인창이 남음 → 계정 전환으로 선물함을 비울 때(`clear`) 확인창도 닫음
- 되돌릴 수 없는 작업이라 Enter를 바로 눌러 실행되면 안 됨 → 열리면 "닫기" 버튼에 포커스. 닫기·바깥 클릭·Esc는 모두 "닫기"로 처리, Tab은 두 버튼 사이만 이동
- **브라우저 확인 중 발견**: 확인창을 열기 전에 버튼을 잠그면 그 버튼이 포커스를 잃어, 닫은 뒤 포커스가 원래 버튼으로 돌아가지 않음 → 호출하는 쪽이 버튼을 `returnFocusTo`로 넘기고, 잠금이 풀린 다음 박자에 포커스를 옮김

### 상세 작업 및 문제 해결

```js
// public/js/giftbox.js
button.disabled = true;   // 확인창이 열린 동안 잠가 겹쳐 열리지 않게 한다
if (!(await window.showConfirmModal({ ...cancelConfirmOptions(gift), returnFocusTo: button }))) {
  button.disabled = false;
  return;
}
```

- 문구는 `textContent`로 넣고 줄바꿈은 CSS(`white-space: pre-line`)로 표시
- 선물함·사용 화면 테스트에서 기본 `confirm()`이 호출되면 실패하도록 해 되돌아가는 것을 막음

### 결과
- 주소 표시 없이 페이지 안에서 확인창이 뜨고, 닫기·Esc·바깥 클릭·취소하기·사용하기를 실제 클릭으로 확인
- 자동 테스트 284건 통과, 핵심 코드 9곳을 하나씩 망가뜨리면 모두 해당 테스트가 실패하는 것까지 확인

---

## 작업하면서 지킨 원칙

- **계정 전환 대응**: 응답을 기다리는 동안 다른 탭에서 계정이 바뀔 수 있으므로, 요청 전(`ensureAction`)과 응답 후(`isCurrent(owner)`) 모두 계정을 확인했다. `account:ready`는 같은 계정으로도 탭 복귀마다 발생하므로 userId를 비교해 실제 변경만 처리했다.
- **늦은 응답 무시**: 필터·탭 전환, 재조회처럼 요청이 겹칠 수 있는 곳은 요청 토큰이나 시퀀스로 마지막 요청의 결과만 적용했다.
- **안전망 유지**: 프론트 가드는 사용성을 위한 것이고, 최종 판단은 각 페이지의 401 처리와 BE가 맡도록 했다.
- **테스트로 확인**: 기능마다 회귀 테스트를 추가하고, 핵심 코드를 일부러 망가뜨렸을 때 테스트가 실패하는지까지 확인했다. 자동 테스트는 #111 시점 88건에서 #128 시점 284건이 되었다.
- **실제 연동 확인**: 로컬 FE+BE+DB로 브라우저에서 시나리오별로 확인하고, PR 본문에 확인한 것과 확인하지 못한 것(Safari, 실제 모바일 기기 등)을 구분해 적었다.

## 남은 과제

- 같은 흐름의 안내 알림창(사용 완료, 취소 실패 등)은 아직 브라우저 기본 `alert()`라 사이트 주소가 표시됨
- `giftuse.js`의 기존 문제: 세션 만료(401) 상태에서 사용하면 "사용 처리가 완료되었습니다."가 잘못 뜰 수 있고, 사용 실패 문구가 개발용 문구임
- 하단 네비 "마이" 버튼의 로그인 판단(이슈 #106 B안)
- 교환권 취소 기능은 운영 DB 마이그레이션(`gifts.cancelled_at`) → BE 배포 → FE 배포 순서로 공개 예정
