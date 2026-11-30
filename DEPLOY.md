# 배포 안내 (가람감정평가법인 제주지사)

정적 사이트입니다. GitHub Pages가 **저장소 루트(`main` 브랜치)**를 배포하며, 공식 주소는 [https://kaaramjeju.co.kr](https://kaaramjeju.co.kr)입니다. (`CNAME` 파일 + 가비아 DNS)

루트에 `index.html`이 있어야 합니다.

## GitHub Pages

이미 연결되어 있습니다. 사이트 루트에서 커밋·푸시하면 반영됩니다.

```bash
cd /workspace/kaaram-jeju
# 편집 후
git add -A && git commit -m "…" && git push origin main
```

미리보기(리다이렉트): `https://ljdavid64-svg.github.io/kaaram-jeju/` → `https://kaaramjeju.co.kr/`

## 사이트맵 (주간 콘텐츠 추가 시)

`sitemap.xml`과 `robots.txt`는 네이버·구글 검색 등록용입니다.

뉴스(`news/`)·인사이트(`insights/`)·사례(`case/`)·칼럼(`column/`) 글을 **새로 올리면** `sitemap.xml`에 해당 절대 URL과 `lastmod`(커밋 날짜, `YYYY-MM-DD`)를 한 항목 추가하세요.

예:

```xml
  <url>
    <loc>https://kaaramjeju.co.kr/news/새-글-파일명.html</loc>
    <lastmod>2026-12-07</lastmod>
    <priority>0.6</priority>
  </url>
```

- URL은 반드시 `https://kaaramjeju.co.kr/`로 시작하는 절대 경로로 적습니다.
- `news.html` 같은 목록 페이지는 이미 들어 있으니 다시 넣지 말고, 목록 카드만 갱신하면 됩니다.
- 글을 수정만 한 경우에는 해당 `<lastmod>`만 오늘 날짜로 바꾸면 됩니다.
- `robots.txt`의 Sitemap 줄은 그대로 둡니다.

## 로컬 미리보기

```bash
python3 -m http.server 8765
# http://127.0.0.1:8765/
```
