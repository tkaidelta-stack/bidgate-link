# bidgate-link

비드게이트 카카오 알림의 [목록 보기]·[바로 가기] 링크가 거쳐 가는 중간 이동 페이지입니다.

카카오는 메시지 링크 도메인(제품 링크 관리 → 웹 도메인)에 사설 IP를 등록받지 않습니다.
그래서 알림 링크는 이 공개 주소(`https://tkaidelta-stack.github.io/bidgate-link/#/bid-notices?q=공고번호`)로 보내고,
이 페이지가 사내 비드게이트(`https://192.168.1.235/#/...`)로 넘깁니다. 회사 와이파이에서만 열립니다.

- 이동할 곳은 `index.html` 의 `SITE` 로 고정되어 있고, 화면 경로(`#/bid-notices?q=…`, `#/pre-specs?q=…`)만 넘깁니다.
- 비드게이트 쪽 설정: `.env` 의 `ALERT_LINK_URL=https://tkaidelta-stack.github.io/bidgate-link`
- 카카오 개발자 사이트: 제품 링크 관리 → 웹 도메인에 `https://tkaidelta-stack.github.io` 등록
