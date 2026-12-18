# bidgate-link

비드게이트 카카오 알림의 [목록 보기]·[바로 가기] 링크가 거쳐 가는 중간 이동 페이지입니다.

카카오는 메시지 링크 도메인(제품 링크 관리 → 웹 도메인)에 사설 IP를 등록받지 않습니다.
그래서 알림 링크는 이 공개 주소(`https://tkaidelta-stack.github.io/bidgate-link/#/bid-notices?q=공고번호`)로 보내고,
이 페이지가 사내 비드게이트(`https://192.168.1.235/#/...`)로 넘깁니다. 회사 와이파이에서만 열립니다.

- 이동할 곳은 `index.html` 의 `SITE` 로 고정되어 있고, 화면 경로(`#/bid-notices?q=…`, `#/pre-specs?q=…`)만 넘깁니다.
- 비드게이트 쪽 설정: `.env` 의 `ALERT_LINK_URL=https://tkaidelta-stack.github.io/bidgate-link`
- 카카오 개발자 사이트: 제품 링크 관리 → 웹 도메인에 `https://tkaidelta-stack.github.io` 등록

## 인증서 설치 안내 (`cert/`)

`https://tkaidelta-stack.github.io/bidgate-link/cert/` — 휴대폰에서 비드게이트 https 인증서 경고를 없애는 설치 안내.

- `bidgate-ca.crt`: 비드게이트 사설 인증기관(AIDQ g2b Private CA) 공개 인증서 (원본 `/data/sjk/test/g2b-data/tls-ca/ca.crt`, 비밀키 없음)
- 아이폰도 같은 `.crt` 를 받는다. GitHub Pages 는 `.mobileconfig` 를 application/octet-stream 으로 내보내 Safari 가 프로파일로 열지 않을 수 있어서, 인증서 형식(application/x-x509-ca-cert)으로 받게 했다
- 휴대폰 보안 정책상 자동 설치는 안 되고, 사용자가 설정에서 승인해야 한다. 카카오톡 안에서 열면 기본 브라우저로 다시 연다
- 인증기관을 새로 만들면 `bidgate-ca.crt` 와 `cert/index.html` 의 지문을 함께 바꾼다
