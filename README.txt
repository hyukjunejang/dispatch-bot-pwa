종합방재센터 출동·통계 AI 분석 봇 - PWA 파일 (v6)

구성 파일
- index.html: 앱 화면, ↻ 최신화(스크립트+이미지 동시 갱신), ▲ 상단 감추기, OG 캐시 무효화(?v=6) 및 Google Apps Script 연결
- manifest.webmanifest: 앱 이름, 홈 화면 표시 이름, 아이콘 설정
- sw.js: 앱 기본 파일 캐시(v6, SKIP_WAITING 지원, 실시간 통계/분석은 인터넷 연결 필요)
- robot-avatar-192.png / robot-avatar-512.png: 홈 화면 및 헤더 아이콘
- og-image.jpg: 카카오톡/메신저 공유 미리보기 전용 1200x630 이미지

연결 주소
- https://script.google.com/macros/s/AKfycbyhCSm0UKJFCm0E6T6NOhF2Bjo6oxqki-kwwrgL1m0dnasDdTIeHC-xPLCq9tnIst89Lw/exec

GitHub 업로드 방법
1. GitHub 저장소(예: dispatch-bot-pwa) 루트에 압축 해제 파일들을 업로드해 덮어씁니다.
2. 저장소 Settings > Pages에서 Deploy from a branch, Branch: main, 폴더: /(root)를 선택합니다.
3. 앱 상단의 [↻ 최신화] 버튼을 누르면 서비스 워커 업데이트, 구 캐시 삭제, 아이콘/OG 이미지 캐시 우회 재조회, 타임스탬프 기반 iframe 재로드를 수행합니다.

참고
- iframe이 비어 있거나 차단 메시지가 나오면 Apps Script의 doGet()에서
  XFrameOptionsMode.ALLOWALL 설정 및 웹앱 배포 권한을 확인해야 합니다.
