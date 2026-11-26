# insta-checker

인스타그램 "내 정보 내보내기"(JSON) 파일을 올리면, **내가 팔로우하지만 나를 팔로우하지 않는 계정** 목록을 보여주는 웹페이지입니다.

- `index.html` 한 파일로 동작 (빌드 과정 없음)
- 파일은 브라우저 안에서만 처리하고 서버로 보내지 않음
- ZIP을 그대로 올리거나 `followers_1.json`(… `followers_2.json`), `following.json`을 직접 올릴 수 있음
- 요약(팔로워 / 팔로잉 / 맞팔 안 함), 최근 팔로우 순 정렬, 검색, 목록 복사

## 실행

`index.html`을 브라우저로 열면 됩니다. `main`에 푸시하면 GitHub Pages로 자동 배포됩니다
(`.github/workflows/deploy-pages.yml`).

## 내보내기 파일 받는 법

1. 인스타그램 앱 → 프로필 → ☰ → 계정 센터
2. 내 정보 및 권한 → 내 정보 내보내기 → 기기로 내보내기
3. 정보: **팔로워 및 팔로잉**, 형식: **JSON**, 기간: **전체 기간**
4. 받은 ZIP을 페이지에 올리기

ZIP 처리는 [JSZip](https://stuk.github.io/jszip/) 3.10.1(CDN)을 사용합니다.
