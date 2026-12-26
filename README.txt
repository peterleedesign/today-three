오늘의 3가지 (Today’s Three) — v1.0
오프라인 단일 페이지 PWA · Made by Mosaic Atelier
================================================================

파일 구성
  index.html             앱 전체 (HTML + CSS + JS 인라인, KO/EN, 라이트/다크)
  manifest.webmanifest   PWA 매니페스트
  sw.js                  서비스 워커 (오프라인 캐시: today-three-v1)
  icons/                 icon.svg · icon-192.png · icon-512.png
                         icon-maskable-512.png · apple-touch-icon.png
  privacy.html           개인정보 처리방침 (한/영) — 스토어 등록용 URL

특징
  · 오늘의 3가지 카드 — 첫 실행 시 기본 예시 3가지가 들어 있고, 전부 편집 가능
      물 한 잔·스트레칭 / 중요한 일 1개 / 정리·마무리
      컨디션 낮은 날 버전: 물 한 잔만 / 5분만 열어보기 / 책상 위 1개만 치우기
  · 상단 “보통인 날 ↔ 컨디션 낮은 날” 전환 스위치
      모드를 바꾸면 카드 3개의 목표 문구가 한 번에 바뀝니다.
      완료 여부는 카드별로 유지되고, 어느 모드로 완료했는지를 함께 기록합니다.
  · 카드 편집(연필 아이콘) — 아이콘(이모지) · 습관 이름 · 보통 목표 · 낮은 날 목표 · 메모
  · 템플릿 갤러리 — 기본 예시 / 건강·루틴 / 공부·집중 / 직장·창작 을 한 번에 적용
  · 오늘 3가지를 모두 체크하면 축하 모달 + CSS 꽃가루 (prefers-reduced-motion 존중)
  · 지난 30일 미니 히트맵(칸마다 3개의 점)
      보통으로 모두 = 초록으로 꽉 찬 칸 · 낮은 날로 완주 = 점선 테두리 칸
      일부만 = 점만 일부 채워진 칸 · 칸을 누르면 그날 기록을 보고 모드/완료를 바꿀 수 있음
  · 연속 N일 · 완료한 날 · 보통으로 완주 · 낮게 완주 · 최고 연속 통계
  · 설정 드로어: 습관 3개 편집 · 템플릿 갤러리 · JSON 내보내기/가져오기 ·
      진행 기록 초기화(두 번 눌러 확인) · 개인정보 처리방침 링크
  · 모든 기록은 localStorage('todaythree:v1')에만 저장 — 계정·서버·분석·광고 없음
  · 영문은 영국식 철자 사용 (colour, centre, customise …)

배포 (GitHub Pages)
  1) GitHub에 저장소 peterleedesign/today-three 생성 (Public)
  2) 이 폴더의 파일 전체를 저장소 루트에 push
  3) Settings → Pages → Build and deployment: Deploy from a branch → main / (root)
  4) https://peterleedesign.github.io/today-three/ 에서 열리고, 홈 화면에 설치됨

업데이트할 때 (캐시 올리기)
  · index.html / 아이콘을 바꿨다면 sw.js 의 CACHE_NAME 을 today-three-v2 로 올리세요.
  · 버전 표기는 index.html 푸터의 footer-ver 를 함께 바꿉니다.

AdMob 배너 자리
  · CSS 변수 --ad-reserve: calc(78px + env(safe-area-inset-bottom, 0px)) 만큼 .app 하단에
    여백을 미리 비워 두었습니다. 나중에 Capacitor + AdMob(320×50)을 붙이면
    배너가 푸터·버튼과 겹치지 않습니다. (토스트도 이 여백 위에 뜹니다)
  · viewport-fit=cover + env(safe-area-inset-*) 로 노치·홈 인디케이터를 피합니다.

Capacitor 메모
  · www 폴더에 이 파일들을 그대로 넣으면 됩니다 (webDir: "www").
  · Android는 safe-area 처리를 위해 viewport-fit=cover + edge-to-edge 설정을 권장.
  · Play 스토어 개인정보 처리방침 URL:
      https://peterleedesign.github.io/today-three/privacy.html
  · 광고를 붙일 때 privacy.html 7항(향후 광고·변경)을 먼저 갱신하세요.

데이터 키
  · localStorage 'todaythree:v1'
      { v:1, lang:'ko'|'en'|null, theme:'light'|'dark'|null, mode:'normal'|'low',
        habits:[ {tpl:'health'} | {tpl:null, icon, title, normal, low, note} ×3 ],
        days:{ 'YYYY-MM-DD': { c: ['normal'|'low'|null ×3] } } }
  · 백업 파일 이름: today-three-backup-YYYY-MM-DD.json
