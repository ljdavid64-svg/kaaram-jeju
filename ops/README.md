# 영업용 상담 로그

- `상담로그.csv` — 스프레드시트·CRM 가져오기용
- `상담로그.xlsx` — Excel (드롭다운: 목적·진행상태, 필터·틀고정)

열: 날짜, 의뢰인, 연락처, 목적(담보/매매/상속증여/보상/경매/기타), 물건지, 진행상태, 담당, 메모, 다음연락일

담당 기본값 예시는 **이정엽**(평가부 차장). 임의 인물 추가 금지.

## IndexNow

검색엔진 재수집용 키. 사이트 루트 `01d4a50129929fdd42b6869f6bae3c91.txt` (내용이 키 자체).

- 키: `01d4a50129929fdd42b6869f6bae3c91`
- 확인 URL: https://kaaramjeju.co.kr/01d4a50129929fdd42b6869f6bae3c91.txt → 200, 본문 키가 그대로 반환됨 (2026-12-04 11:58 KST, Pages 배포 커밋 `c9e0081`)
- 제출: 사이트맵 65개 URL, JSON `{host, key, keyLocation, urlList}`

| 엔드포인트 | HTTP | 본문 | 시각 (KST) |
|---|---|---|---|
| https://api.indexnow.org/indexnow | 202 Accepted | (empty) | 2026-12-04 11:58 |
| https://searchadvisor.naver.com/indexnow | 200 OK | (empty) | 2026-12-04 11:58 |
| https://www.bing.com/indexnow | 200 OK | (empty) | 2026-12-04 11:58 |

200/202는 접수 완료. IndexNow 공유 엔드포인트(api.indexnow.org)는 Bing·Yandex 등 참여 엔진에도 전달된다.
