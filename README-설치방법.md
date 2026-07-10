# PULSEORIGN STUDIO — 앱 설치 가이드

이 폴더는 홈 화면/독에 설치되는 **PWA 앱 패키지**입니다.
파일 구성: `index.html`(앱 본체) · `manifest.webmanifest` · `sw.js` · `icons/`

PWA는 **https 주소에서 열어야** 설치가 가능합니다. 무료로 5분이면 됩니다.

---

## 1단계 — GitHub Pages에 무료 호스팅 (한 번만)

1. https://github.com 가입 후 로그인 → 우측 상단 **+ → New repository**
2. Repository name: `pulseorign` (아무거나 가능) → **Public** 선택 → Create
3. 만들어진 저장소에서 **uploading an existing file** 클릭
   → 이 폴더 안의 **모든 파일과 icons 폴더**를 통째로 드래그해서 업로드 → Commit
4. 저장소 **Settings → Pages** → Branch를 `main` / `(root)`로 선택 → Save
5. 1~2분 뒤 `https://내아이디.github.io/pulseorign/` 주소가 생깁니다

> 이후 앱을 업데이트할 땐 새 index.html만 다시 업로드하면 끝.

## 2단계 — 아이폰에 설치

1. **Safari**로 위 주소 접속
2. 공유 버튼(⬆︎) → **홈 화면에 추가**
3. 홈 화면에 PULSEORIGN 아이콘 생성 — 주소창 없는 전체화면 앱으로 실행됩니다

## 3단계 — 맥에 설치

- **Safari**: 주소 접속 → 메뉴 **파일 → Dock에 추가** → 독에서 독립 앱처럼 실행
- **Chrome**: 주소창 우측 설치 아이콘(⊕) → **앱 설치**

---

## 참고 사항

- 한 번 설치하면 서비스워커가 앱을 캐시해서 **오프라인에서도 실행**됩니다
  (구글 폰트는 최초 1회 온라인 접속 시 캐시됨)
- 아이폰 앱에서 만든 영상은 저장 시 공유 시트가 뜹니다 → **파일에 저장** 후
  사진 앱으로 옮겨 유튜브에 업로드하세요
- 4K 고속 렌더는 기기 성능을 따릅니다. 아이폰에서 4K가 버거우면 FHD를 쓰세요
- 맥에서 진짜 네이티브 .app(더블클릭 실행 파일)이 필요하면 Electron으로
  감싸는 방법도 있습니다 — 원하시면 다음에 패키지로 만들어 드릴 수 있어요
