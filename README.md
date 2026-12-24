# 🪴 다육수첩 (나만의 다육·식물 관리 앱)

아이폰 홈 화면에 바로 추가해 앱처럼 쓸 수 있는 개인용 다육이·식물 검색 사전입니다.

## 포함된 파일
- `index.html` : 메인 앱 (한글 자모·초성 검색, 30종 식물 사전, 내 화분 물주기 기록·메모, 직접 식물 추가)
- `plants.json` : 30종 식물 데이터 (추후 GitHub 웹에서 바로 편집하거나 파이썬으로 관리 가능)
- `assets/logo.png` : 앱 상단 로고
- `assets/apple-touch-icon.png` : 아이폰 홈 화면 앱 아이콘 (180×180)
- `assets/icon-192.png`, `assets/icon-512.png`, `manifest.json`, `sw.js` : PWA 앱 설치 및 오프라인 지원
- `robots.txt`, `.nojekyll` : 검색엔진 노출 차단 및 GitHub Pages 최적화

---

## 나만 쓰는 모바일 앱으로 띄우는 법

### 방법 1. 완전 비공개로 나만 쓰기 (추천: GitHub Private + Vercel)
1. GitHub에서 **Private(비공개)** 저장소를 하나 만듭니다. (예: `my-dayuk-note`)
2. 압축을 푼 폴더 안의 모든 파일(`index.html`, `plants.json`, `assets/` 등)을 저장소에 업로드합니다.
3. Vercel에서 해당 Private 저장소를 Import 후 **Deploy**를 누르면 나만 아는 주소가 생성됩니다.

### 방법 2. GitHub Pages로 바로 띄우기 (무료)
1. GitHub에서 새 저장소를 만들고(예: `dayuk-note-7392`처럼 추측하기 어려운 이름 추천) 압축을 푼 파일들을 업로드합니다.
2. 저장소 상단 **Settings → Pages → Build and deployment**에서 Branch를 `main` / `/ (root)`로 선택 후 **Save**합니다.
3. 1~2분 뒤 상단에 뜨는 `https://내아이디.github.io/저장소이름/` 주소로 접속합니다.
   *(검색엔진 차단용 `robots.txt`와 `noindex`가 이미 들어가 있어 검색에 노출되지 않습니다.)*

---

## 아이폰 홈 화면에 앱처럼 추가하기
1. 아이폰 **Safari**에서 배포된 주소를 엽니다.
2. 하단 **공유 버튼(네모+위쪽 화살표)**을 누릅니다.
3. **홈 화면에 추가**를 선택하면 귀여운 민트 다육이 화분 아이콘으로 바탕화면에 설치됩니다!
