# 지킬 기능 — bakerydemo

Wagtail 8.1 · Django 6 · Python 3.12로 올린 뒤에도 그대로여야 하는 기능.
한 줄은 「유저가 하는 일 → 보이는 결과」다. 2026-12-09에 지금 버전(Django 4.0 · Wagtail 2.16)을 띄워 줄마다 실제로 해 보고, 그렇게 되는 줄만 남겼다.
기준 데이터: 저장소의 `bakerydemodb`(페이지 31 · 이미지 37). 사이트 호스트는 `127.0.0.1:8000`.

## 메뉴
- 어느 화면에서든 위 메뉴(Breads · Locations · Blog · Gallery · Contact Us · About)를 누르면 그 화면으로 간다. 로고를 누르면 `/`로 간다.
- 홈이 아닌 화면에는 경로 표시가 나오고 마지막 칸이 현재 화면 이름이다. 홈에는 나오지 않는다.
- 좁은 화면(400px)에서는 메뉴가 접혀 있고, ☰ 단추를 누르면 여섯 항목이 펼쳐지고, 다시 누르면 접힌다. 이때 검색창은 보이지 않는다.
- 넓은 화면(1200px)에서는 메뉴와 검색창이 항상 보이고 ☰ 단추는 없다.
- 푸터에 저작권 문구와 외부 링크 3개(GitHub · 트위터 · wagtail.org)가 나온다.
- 탭 제목은 "Wagtail demo bakery <화면 제목>"이다.

## 홈
- `/`를 열면 히어로(제목 "Welcome to the Wagtail Bakery!" · 소개문)와 "Learn more about Wagtail" 단추가 나오고, 단추를 누르면 `/about/`으로 간다.
- 홍보 영역 "Our most excellent bread"가 나온다.
- 추천 영역 Breads · Locations · Blog가 각각 하위 페이지 4개 · 3개 · 6개를 보여 준다.

## 블로그
- `/blog/`를 열면 글 6개가 게시일 최신순으로 나온다: The Great Icelandic Baking Show(2019-03-21) → Desserts with Benefits(02-24) → Bread and Circuses(02-14) → The Joy of (Baking) Soda(02-08) → The Greatest Thing Since Sliced Bread(02-02) → Tracking Wild Yeast(01-12). 카드마다 게시일과 저자가 같이 나온다.
- 목록 위에 태그 8개가 이름순으로 나온다: baking · dessert · fermentation · fire · grain · sandwich · soda · yeast.
- 태그 yeast를 누르면 "Viewing all blog posts by yeast"와 함께 그 태그의 글 3개(Tracking Wild Yeast · Bread and Circuses · The Joy of (Baking) Soda)만 남는다. 이 순서는 게시일순이 아니라 지금 나오는 순서 그대로다.
- 태그 baking을 누르면 The Greatest Thing Since Sliced Bread 1개만 남는다.
- 없는 태그 주소(`/blog/tags/nope/`)를 열면 블로그 목록으로 돌아가고 `There are no blog posts tagged with "nope"` 안내가 뜬다.
- 슬러그 없는 `/blog/tags/`를 열면 안내 없이 블로그 목록으로 돌아간다.
- 글을 열면(예: Tracking Wild Yeast) 부제 "The art of cultivating yeast"가 달린 히어로, 소개문, 저자(Roberta Johnson), 게시일(Jan. 12, 2019), 본문, 태그 단추(yeast · fermentation)가 나오고, 태그 단추를 누르면 그 태그의 글만 남는다.

## 빵
- `/breads/`를 열면 빵 11개가 한 쪽에 나오고, 카드마다 원산지(Origin)와 종류(Type)가 보인다. 예: Bolani — Afghanistan / Flatbread, Black bread — Scandinavia / Rye bread, Anadama — United States (New England) / Yeast bread.
- `?page=2` · `?page=abc` · `?page=99`로 가도 1쪽이 나온다. 쪽 나누기 막대에는 previous · next만 보이고 둘 다 비활성이다.
- 빵을 열면(예: Anadama) 이름, 원산지, 종류가 나온다.

## 매장
- `/locations/`를 열면 매장 6곳이 제목순으로 나온다: Akranes · Hof · Höfn · Reykjavik · Selfoss · Vik. 카드마다 주소와 "Map" 링크(`google.com/maps/?q=위도,경도`)가 있다. 주소(URL)의 이름과 제목이 다르다: `/locations/london/` = Vik, `/locations/new-york/` = Hof, `/locations/wellington/` = Selfoss.
- 매장을 열면 요일별 영업시간이 나온다. 예: Reykjavik — MON 9 a.m. – 6 p.m., TUES 9 a.m. – 8 p.m., WED 6 a.m. – 6 p.m., THUR 9 a.m. – 10 p.m., FRI 9 a.m. – 6 p.m., SAT 9 a.m. – 1 p.m., SUN Closed. 쉬는 날은 "Closed"로 나온다.
- 영업 시간 안이면 "This location is currently open", 밖이면 "Sorry, this location is currently closed"가 나온다. 시각을 바꿔 확인한 결과: 수 23:00 — 셋 다 closed, 수 07:00 — Reykjavik만 open, 금 12:00 — Vik만 closed, 일 12:00 — Vik만 open. 문 닫는 시각 정각(일 12:00, Vik)은 open이다.
- 매장 화면에 주소와 지도(Google 지도 스크립트)가 나온다.

## 갤러리 · 소개
- `/gallery/`를 열면 히어로와 함께 이미지 11개가 제목(Breads 1, Breads 2, …)과 같이 나온다.
- `/about/`을 열면 "Welcome to the Wagtail Demo Site!" 본문이 나온다.

## 검색
- 검색창에 `yeast`를 넣고 제출하면 "You searched for “yeast”"와 함께 `Blog post: Tracking Wild Yeast` 1건이 나온다.
- `bread` → 빵 2건(Bagel · Black bread)과 글 4건. 빵 결과 머리말은 `Bread`(콜론 없음), 글은 `Blog post:`.
- `iceland` → `Location:` 6건(Hof · Reykjavik · Vik · Selfoss · Höfn · Akranes)과 `Blog post: The Great Icelandic Baking Show`.
- `bagel` → 빵 Bagel 1건. `Reykjavik` → `Location: Reykjavik` 1건.
- 맞는 것이 없으면(`zzzzqq`, `london`) "No results found". 검색어가 비어 있거나 `/search/`만 열면 "You didn’t search for anything!".
- 검색할 때마다 그 검색어(소문자로)와 하루 조회 수가 기록된다.

## 문의
- `/contact-us/`를 열면 안내 문구와 함께 필수(`*`) 입력 5개가 나온다: Subject · Your Name · Your Email · Purpose(Comment / Question / Feedback) · Body.
- 아무것도 채우지 않고 보내면 같은 화면에 "This field is required." 오류가 나온다.
- 모두 채워 보내면 감사 화면 "Thanks! We've received your message and will get back to you shortly."가 뜬다.
- 보낸 내용이 저장되고(제출 목록에 Subject · 이름 · 이메일 · Purpose · Body가 그대로 남는다), 메일이 `From: you@example.com` → `To: us@example.com`, 제목 "Contact message from Wagtail Demo site"로 나간다(개발 설정은 콘솔 출력).
- 보안 토큰 없이 보내면 403이다.

## 외부 연동 API
- `/api/v2/pages/`는 페이지 30개(`total_count` 30)를 한 번에 20개씩 보낸다. 항목은 `id` · `meta` · `title` 세 키이고, `meta`는 `type` · `detail_url` · `html_url` · `slug` · `first_published_at` · `locale` 여섯 키다. 주소 값은 `http://127.0.0.1:8000/…`로 나온다.
- 한 페이지 상세(`/api/v2/pages/<id>/`)의 `meta`에는 `alias_of` · `parent` · `search_description` · `seo_title` · `show_in_menus`가 더해진다.
- 질의가 먹는다: `?type=blog.BlogPage` → 6건. `?order=title` · `?order=-first_published_at` → 정렬. `?search=yeast` → Tracking Wild Yeast 1건. `?slug=wild-yeast` → 1건. `?limit=2&offset=1` → 2건(Breads · Anadama)이고 `total_count`는 30. `?locale=en` → 30건.
- `?limit=500`은 400 `limit cannot be higher than 20`, `?fields=origin,bread_type`는 400 `unknown fields`, `?tags=…`는 400이다. 지금 노출되는 값은 위 기본 키뿐이다.
- `/api/v2/images/`는 37개이고 항목마다 `download_url`(`/media/original_images/…`)이 있다. `/api/v2/documents/`는 응답하지만 0개다.
- `/sitemap.xml`은 페이지 30개 주소를 보여 준다.

## 데이터
- DB에 페이지 31개(루트 포함, 공개 30개)와 이미지 37개가 있고, 위 화면들이 그 내용을 그대로 보여 준다. 올린 뒤에도 같은 개수와 같은 화면이어야 한다.
- 함께 보존돼야 하는 것: 태그 13 · 빵 종류 18 · 원산지 25 · 재료 5 · 영업시간 42 · 저자 4 · 컬렉션 4 · 푸터 문구 1 · 관리자 계정 1 · 그룹 2 · 그룹 페이지 권한 7 · 제출된 문의 1건.
