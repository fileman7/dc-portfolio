# DC 실행 체크

Google Apps Script 웹 앱을 안드로이드 홈 화면에서 앱처럼 열기 위한 PWA 껍데기예요.

- `index.html`: 웹 앱(`…/exec`)을 전체 화면으로 띄워요
- `manifest.webmanifest`, `icon-*.png`: 홈 화면 아이콘과 이름
- `sw.js`: 껍데기 파일만 캐시해요 (데이터는 캐시하지 않아요)

웹 앱은 배포한 본인 계정에서만 열려요.
