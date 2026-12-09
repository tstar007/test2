# 올리기를 막는 것 · 깨질 수 있는 기능 — Wagtail 8.1 · Django 6 · Python 3.12

2026-12-09 점검. 저장소는 고치지 않았다. Python 3.12 + Django 6.0.11 + Wagtail 8.1.1 환경을 따로 만들어, 저장소 코드와 DB의 사본으로 돌려 본 결과다.
현재 버전: Django 4.0 · Wagtail 2.16 (`requirements/base.txt:1-3`). 경로는 저장소 루트 기준.

## 1. 막는 것 — 어느 패키지가 어느 판 범위를 요구하는가

| # | 막는 것 | 요구하는 범위 | 근거 |
|---|---|---|---|
| 1 | `wagtail` 고정 | Wagtail 8.1.1은 `Python>=3.11`, `Django>=5.2` | 지금 `requirements/base.txt:3`(`wagtail>=2.16,<2.17`), `:1`(`Django>=4.0,<4.1`). pip 해석: `Cannot install wagtail<2.17 and >=2.16 and wagtail==8.1.1 … conflicting dependencies`, `Cannot install Django<4.1 and >=4.0 and wagtail==8.1.1` |
| 2 | Wagtail 8.1이 같이 당겨 오는 판 | `django-modelcluster>=6.5,<7`, `django-taggit>=5,<7`, `django-treebeard>=4.8,<6`, `djangorestframework>=3.18,<4`, `modelsearch>=1.3.2,<1.4` | `wagtail-8.1.1.dist-info/METADATA:30-52`. 설치된 판: modelcluster 6.5.1, taggit 6.1.0, treebeard 5.3.1 |
| 3 | `django-debug-toolbar` | Django 6 지원은 9.0.0에서 확인. 현재 상한 `<4`는 3.8.1이 깔리고 실패한다 | `requirements/base.txt:5`. 3.8.1: `debug_toolbar/panels/staticfiles.py:6 ImportError: cannot import name 'get_storage_class' from 'django.core.files.storage'`. 9.0.0으로 바꾸면 통과. `urls.py:5,24`는 `DEBUG`와 무관하게 이 도구를 불러온다 |
| 4 | `wagtailfontawesome` | 최신 1.2.1도 Wagtail 8.1을 지원하지 않는다 | `settings/base.py:65`, `templates/includes/head.html:30-31`. 1.2.1 `wagtail_hooks.py:2`는 `pkg_resources`(setuptools 81 미만)가 필요하고, `:11`이 `wagtail.core.hooks`를 import하며 실패하면 `:13`의 옛 `wagtail.wagtailcore`로 떨어져 `ModuleNotFoundError: No module named 'wagtail.wagtailcore'`. 대체 수단이 필요하다 |
| 5 | `django-storages` | 1.8은 Django 6에서 import 실패. 최신(1.14.6)으로 올려야 한다 | `requirements/production.txt:9`. `storages.backends.s3boto3` → `ImportError: cannot import name 'force_text' from 'django.utils.encoding'` |
| 6 | `elasticsearch==5.5.3` · 백엔드 `elasticsearch5` | 8.1의 백엔드는 `elasticsearch7/8/9`, `opensearch2/3`뿐 | `requirements/production.txt:2`, `settings/production.py:51,54`. `wagtail/search/backends/` 목록에 `elasticsearch5`가 없다 |
| 7 | `wagtail.core` 전체 | 8.1에는 `wagtail.core` 패키지가 없다 | `settings/base.py:60`, `urls.py:9`, `base/blocks.py:3`, `search/views.py:5`, `base/templatetags/navigation_tags.py:3`, `base/management/commands/load_initial_data.py:8`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9,11`, 마이그레이션 8개(`base 0001·0002`, `blog 0001·0003`, `breads 0001·0003`, `locations 0001·0003`). 실행: `ModuleNotFoundError: No module named 'wagtail.core'` |
| 8 | 패널 이름 | `edit_handlers` · `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel` · `PageChooserPanel`이 없다(`wagtail.admin.panels.FieldPanel`로 통일) | `base/models.py:8-19`, `blog/models.py:13,16,18`, `breads/models.py:7-8,14`, `locations/models.py:10,13` (사용 24곳) |
| 9 | `wagtail.contrib.modeladmin` | 8.1 본체에서 빠졌다 | `settings/base.py:57`, `base/wagtail_hooks.py:1-2,71-72`. 실행: `ModuleNotFoundError: No module named 'wagtail.contrib.modeladmin'` |
| 10 | `wagtail.search.models.Query` | `wagtail.contrib.search_promotions.models.Query`로 이동(`wagtail/contrib/search_promotions/models.py:12`) | `search/views.py:6,38-41` |
| 11 | Python 버전 | Wagtail 8.1은 3.11 이상 | `Dockerfile:1,33`(3.9), `runtime.txt:1`(3.10.2), 지금 `.venv`는 3.10 |

복사본에서 7~10과 3~4를 기계적으로 처리한 뒤(이름 치환 · 모델 관리자와 아이콘 앱 제거 · 디버그 툴바 9.0.0) `manage.py check`가 통과했다. 남은 것은 경고 1건(`wagtailadmin.W003`)뿐이었다.

## 2. `keep.md` 기능마다 위험

같은 요청 46개(화면 26 · API 13 · 매장 열림 4 · 문의 3 · 제출 수)를 지금 버전과 복사본에 보내 응답을 비교했다. 44개가 같았고 2개가 달랐다(`/no-such/`의 개발용 오류 화면은 비교 대상이 아니고, 검색 `bread` 하나).

| `keep.md` 기능 | 위험 | 결과와 근거 |
|---|---|---|
| 메뉴 (이동 · 경로 표시 · 푸터 · 탭 제목) | 낮음 | 메뉴 항목 · 경로 표시 · 탭 제목 동일. **아이콘만 위험**: 위 4번 대체 전에는 집 아이콘(`templates/tags/breadcrumbs.html`)과 푸터 소셜 아이콘(`templates/includes/footer.html`)이 사라진다 |
| 메뉴 ☰ 단추 · 모바일 검색창 숨김 | 낮음 | Bootstrap 3 · jQuery 정적 파일(`templates/base.html`)이라 Wagtail과 무관. 다만 새 환경에서 Edge로는 확인하지 못했다 |
| 홈 | 낮음 | 응답 동일(히어로 · 홍보 · 추천 4/3/6개) |
| 블로그 (순서 · 태그 · 없는 태그 · 상세) | 낮음 | `/blog/`, `/blog/tags/yeast/`, `baking/`, `nope/`, `tags/`, 글 2개 모두 동일. 태그 화면 제목이 비는 동작도 그대로 |
| 빵 | 낮음 | `/breads/`, `?page=99`, 빵 상세 동일 |
| 매장 (영업시간 · 열림/닫힘) | 낮음 | 4개 시각(수 17시 · 수 23시 · 금 12시 · 일 12시) × 3개 매장의 문구 동일 |
| 갤러리 · 소개 | 낮음 | 동일 |
| **검색** | **중간** | `bread` 검색에서 **Bagel이 빠진다**(지금 빵 2건 + 글 4건 → 복사본 빵 1건 + 글 4건). `update_index` 뒤에도 같다. `yeast` · `iceland` · `london` · `bagel` · `Reykjavik` · 빈 검색은 동일. 원인은 DB 검색 엔진 교체(`modelsearch` 의존, 위 2번)로 보이나 확정하지 못했다. 코드: `search/views.py:19-31` |
| 검색어 기록 | 낮음 | 마이그레이션 `wagtailsearchpromotions.0004_copy_queries`가 복사한다. 기존 기록 내용 일치는 보지 않았다 |
| 문의 (필드 · 오류 · 감사 화면 · 저장 · 메일) | 낮음 | 빈 제출 오류, 정상 제출 감사 화면, 메일 제목 · 보내는/받는 주소 · 본문 동일. 제출이 저장됐다 |
| 외부 연동 API | 낮음 | 13개 요청(목록 · 상세 · 정렬 · 검색 · `limit`/`offset` · 오류 메시지 · images · documents) 응답 JSON 전부 동일. 오류 `limit cannot be higher than 20`도 같다 |
| 데이터 | 낮음 | `migrate` 통과(2.16 DB → 8.1, 오류 없음). 개수 동일: 페이지 31 · 이미지 37 · 태그 13 · 원산지 25 · 영업시간 42. 렌디션 파일 내용은 비교하지 않았다 |
| **운영의 정적 파일 · 이미지 저장** | **높음** | 운영 설정을 Django 6에서 읽으면 `STORAGES.staticfiles = StaticFilesStorage`, `STORAGES.default = FileSystemStorage`. `STATICFILES_STORAGE`(`settings/production.py:92`)와 `DEFAULT_FILE_STORAGE`(`:101,110`)는 무시된다. 그러면 WhiteNoise 해시 · 압축과 S3 · GCS 저장이 꺼진다. `global_settings.py`에 두 이름이 0건 |

## 3. 막지는 않지만 올리면 꼭 필요한 것
- `makemigrations --check`가 새 마이그레이션 2개를 요구한다: `base 0007`(`formfield` choices · default_value, `formpage` from_address · to_address)과 `blog 0004`(`blogpagetag.tag`). `.travis.yml:24`가 이 검사를 돌린다.
- `BASE_URL`(`settings/dev.py:8`, `settings/production.py:34`)을 `WAGTAILADMIN_BASE_URL`로 바꾸라는 경고 `wagtailadmin.W003`이 뜬다.
- 올린 뒤 `update_index`를 돌려야 검색이 채워진다.

## 4. 확인하지 못한 것
- 복사본에서 편집 화면(`/admin/`)과 편집 바는 열어 보지 않았다.
- S3 · GCS · Elasticsearch · uWSGI · Docker 이미지는 실제로 돌리지 않았다. `uwsgi`는 이 Windows 환경에서 빌드가 실패했는데, 환경 탓인지 판 탓인지 구분하지 못했다.
- `boto3==1.9.189` · `google-cloud-storage==1.20.0` · `aws-requests-auth` · `django-redis` · `django_cache_url` · `dj-database-url` · `whitenoise`는 Django 6 아래에서 import만 확인했고(`whitenoise 5.0.1`, `django-redis 5.2.0` 등 통과) 동작은 확인하지 못했다.
- 비교한 복사본은 이름 치환 · 모델 관리자 · 아이콘 앱 제거를 거친 것이라, "기능 동일"은 이 수정을 한 뒤의 결과다. 저장소 그대로는 위 1~11 때문에 기동하지 않는다.

## 권고 순서
1. 고정판 정리: Django · wagtail(1), 디버그 툴바(3), `django-storages`(5), Python 3.12 환경(11)
2. 이름 치환과 마이그레이션 import(7~10), 아이콘 대체(4)
3. 저장소 설정을 `STORAGES`로, 검색 백엔드 교체(6)
4. `makemigrations`로 새 마이그레이션 2개 만들기, `WAGTAILADMIN_BASE_URL` 설정
5. `keep.md`의 줄을 화면에서 다시 해 보며 검색 `Bagel` 차이를 따로 따져 보기
