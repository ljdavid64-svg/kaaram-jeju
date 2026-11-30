# 가람감정평가법인 제주지사 — 소개 사이트

공식 주소: [https://kaaramjeju.co.kr](https://kaaramjeju.co.kr)

(주)가람감정평가법인 제주지사(제주지점)용 정적 멀티페이지 사이트입니다.  
본사 브랜드(「가치와 사람」, 네이비 CI)와 현대적 감정평가 사무소형 레이아웃을 섞었습니다. 빌드 도구 없이 HTML/CSS/JS만으로 동작하며, GitHub Pages(`main` 루트)로 배포합니다.

## 미리보기

로컬 서버(권장):

```bash
cd /workspace/kaaram-jeju
python3 -m http.server 8765
```

브라우저에서 [http://127.0.0.1:8765/](http://127.0.0.1:8765/) 로 접속합니다.

또는 `index.html`을 브라우저로 직접 열어도 됩니다. (글꼴·지도는 인터넷 연결 필요)

## 페이지 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 홈 — 히어로, 가치 제안, 업무 개요, 절차, CTA |
| `expertise.html` | 업무분야 |
| `about.html` | 소개 · 지사 문의 창구 |
| `contact.html` | 오시는 길 · 문의 |
| `assets/css/style.css` | 공통 스타일 |
| `assets/js/main.js` | 헤더·모바일 메뉴·스크롤 리빌 |
| `logo.png` / `img/` | 로고·히어로 이미지 |

## 디자인 참고

- **본사(kaaram.com)**: 슬로건 「가치와 사람」, 네이비 톤, 업무분야 용어(담보·경매, 자산재평가, 어업권 등), 본사 주소·전화
- **레이아웃 분위기**: 스티키 헤더, 넘버드 카드, 절차 스텝, CTA 밴드 등 모던 부티크형 구성(타사 문구·로고·실적·인물 정보는 사용하지 않음)
- **팔레트**: 네이비 `#0F2758` + 틸 `#2A7A7B` + 크림 배경 (본사 레드 액센트는 절제)

## 확인이 필요한 항목 `[확인 필요]`

사이트에 공개 확정하지 않고 플레이스홀더로 둔 항목입니다.

1. **지도 핀** — Google Maps 임베드 + 카카오/네이버/Google 「지도 앱에서 열기」 반영. 정확한 출입구는 지도 앱에서 재확인
2. **추가 구성원 소개** — 현재는 지사 문의 카드만 표기. 임의 인물·직함 추가 금지
3. **카카오톡 채널** — 채팅 CTA: `http://pf.kakao.com/_MxkfxiX/chat`로 바로 연결합니다.
4. **본사 실적·자본금·구성원 수 등 HQ 통계** — 제주지사 사이트의 자체 실적으로 인용하지 않음. 필요 시 본사 링크만 유지
5. **안정 호스팅** — 공식 도메인 `https://kaaramjeju.co.kr` 연결 완료. 배포 절차는 `DEPLOY.md` 참고

## 공개 확인된 정보

- 지사 주소: **제주특별자치도 제주시 연삼로 366, 3층 300호**
- 지사 전화: **064-757-2333**
- 지사 팩스: **064-702-2336**
- 지사 이메일: **kaaram21@kapaland.co.kr**
- 상담시간: **평일 09:00–18:00**
- 본사: (주)가람감정평가법인, 서울 서초구 남부순환로364길 8-9 (양재동, 가람빌딩) 4층, TEL **02-556-0048**, [https://kaaram.com](https://kaaram.com)

## 주의

- 타 사무소(예: W감정평가)의 문구·로고·팀·실적을 복사하지 않았습니다.
- `_archive/` 에는 이전 단일 페이지 초안이 보관되어 있습니다.


## 사이트맵

`sitemap.xml`(공개 HTML 전체)과 `robots.txt`를 루트에 둡니다. 주간 루틴으로 뉴스·인사이트·사례·칼럼 **새 글**을 추가할 때는 `sitemap.xml`에 `https://kaaramjeju.co.kr/...` 절대 URL과 `lastmod`를 함께 넣어 주세요. 자세한 예는 `DEPLOY.md`를 참고합니다.

## 영업 운영

- 상담 로그: `ops/상담로그.csv`, `ops/상담로그.xlsx`
- 배포 준비: `deploy/` + `deploy/DEPLOY.md`

## 상담 문의 폼 (Web3Forms)

`contact.html` 문의 폼은 mailto 대신 **Web3Forms** `fetch` POST로 제출합니다.  
수신: `kaaram21@kapaland.co.kr`

1. [web3forms.com](https://web3forms.com)에서 `kaaram21@kapaland.co.kr`로 Access Key 발급(이메일 인증)
2. `assets/js/form-config.js`의 `accessKey`에 UUID 붙여넣기(또는 시크릿 `WEB3FORMS_ACCESS_KEY`로 부모 에이전트에 전달)
3. 자세한 절차: `ops/WEB3FORMS.md`

키가 없으면 제출 시 한국어 안내 + 전화/카카오톡 유도만 표시됩니다.
