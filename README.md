# ⚡ 인버터 점검 매뉴얼

현장에서 폰으로 바로 쓸 수 있는 **인버터 점검 및 고장진단 매뉴얼** PWA입니다.

## 📱 주요 기능

- 컨버터부 다이오드 점검 (정방향/역방향)
- 평활회로 캐패시터 점검
- 인버터부 다이오드 + IGBT 트랜지스터 점검
- 고장진단 (증상별 점검 순서 + 흐름도)
- 문제별 해결 (고조파·과부하·과전류·과전압·과열·지락 등)
- **오프라인 사용 가능 (PWA)**

---

## 🚀 GitHub Pages 배포 방법

### 1단계 — Repository 생성
1. GitHub 접속 → **New repository**
2. Repository name: `inverter-manual`
3. **Public** 선택 → **Create repository**

### 2단계 — 파일 업로드
아래 파일을 모두 업로드하세요:

```
index.html
manifest.json
sw.js
icon-192.png
icon-512.png
README.md
```

> **업로드 방법**: repository 페이지에서 `Add file` → `Upload files` → 파일 전체 드래그 앤 드롭 → `Commit changes`

### 3단계 — GitHub Pages 활성화
1. Repository → **Settings** → 좌측 **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / `/ (root)` 선택 → **Save**
4. 약 1~2분 후 아래 주소로 접속 가능:

```
https://[본인GitHub아이디].github.io/inverter-manual
```

---

## 📲 폰에 앱으로 설치하는 방법

### 안드로이드 (Chrome)
1. 위 주소를 Chrome으로 열기
2. 주소창 오른쪽 **⋮ 메뉴** → **홈 화면에 추가**
3. 앱 아이콘으로 설치 완료 ✅

### 아이폰 (Safari)
1. Safari로 열기
2. 하단 **공유 버튼(□↑)** → **홈 화면에 추가**
3. 앱 아이콘으로 설치 완료 ✅

> 설치 후에는 **인터넷 없이도** 사용 가능합니다.

---

## ⚠️ 안전 주의사항

- 전원 차단 후 **최소 5분 대기** (콘덴서 잔류전압)
- 작업 전 DC 단자 전압 **0V 확인** 필수
- 절연 장갑 착용

---

제작: 정엔지니어링(주)
