# 챕터엑스 세일 캘린더

챕터엑스 입점 플랫폼 10곳(공식몰(카페24) · 무신사 국내·글로벌 · 29CM · 롯데온 · 에이블리 · KREAM · 굿웨어몰 · 크리스몰 · 롯데백화점몰 · 레저디)의 기획전·세일 일정을 한 달력에 모은 정적 웹앱입니다. 로맨티누어 세일 캘린더(Jeewon914/JW 저장소의 `sale-calendar/`)와 같은 구조입니다.

- 주소: https://kkcworks.github.io/chapterx-sale-calendar/
- `index.html` — 캘린더 페이지 (월간 / 세로 / 목록 보기)
- `events.json` — 행사 데이터(기준 데이터). 행사 추가·수정, 시작일 실측 결과(`verified`, `verifiedNote`, `best`)는 이 파일을 고쳐 커밋합니다.
- `config.js` — Supabase URL·anon key를 넣으면 폰에서 직접 추가·수정 가능 (비워 두면 읽기 전용)

## events.json 항목
`platform`은 무신사(국내) / 무신사 글로벌 / 29CM / KREAM / 롯데온 / 에이블리 / 롯데백화점몰 / 공식몰 / 굿웨어몰 / 크리스몰 / 레저디 / 기타 중 하나입니다.

`id, platform, name, start, end, kind(main|spot), confirmed, cond, coupon, couponNote, cats{표시용 카테고리: 할인율}, best{상의·하의·아우터·가방·고글·잡화: 체감 할인율 %}, memo, verified(실측일), verifiedNote, updatedAt`

공개 저장소이므로 원가·재고·매출 수치는 넣지 않습니다. 원본 세일시트(엑셀)는 별도 비공개 저장소에 보관하고, 이 캘린더에는 행사 일정과 할인율만 옮깁니다.

## 실측용 브랜드 페이지
- 무신사: https://www.musinsa.com/brand/chapterx/products?gf=A
- 29CM: https://www.29cm.co.kr/store/brand/91577?brandId=91577&page=1
- 에이블리: https://mobile.a-bly.com/markets/105679
- 롯데온: https://www.lotteon.com/p/display/seller/sellerShop/SLO1000000222561
