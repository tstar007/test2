# 문제 기록 (초안) — Wagtail 8.1 · Django 6 · Python 3.12로 올리기

초안이다. 무엇을 올릴지는 고르는 사람이 정한다. 각 문제 끝의 `올림 [ ]`에 표시하면 된다.
출처: `notes/request.md`(요청), `notes/gap.md`(차이 분석), `notes/keep.md`(지킬 기능). 경로는 저장소 루트 기준.
범위: 올리기를 **막는** 줄, 그리고 `keep.md`·`request.md`의 기능을 **깨뜨릴 수 있는** 줄만 문제로 올렸다. 나머지는 맨 아래 「올리지 않은 줄」에 이유와 함께 모았다.

`gap.md`와 다른 점 (이 초안에서 바로잡거나 더한 것)
- `gap.md` 1번 표 8행은 `PageChooserPanel`도 8.1에 없다고 적었으나 틀렸다. 8.1에 남아 있다(`wagtail/admin/panels/page_chooser_panel.py:6`). 없는 것은 `edit_handlers` 모듈과 `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel`이다. P-03에 반영했다.
- P-12(픽스처 적재)는 `gap.md`에 없던 것이다. 코드를 읽어 찾았고 실행은 하지 않았다(추측).
- 공식 문서 근거(Wagtail 3.0 · 5.0 · 6.0 노트, Django 5.1 노트)를 몇 줄에 붙였다.

## 한눈에 보기

| ID | 문제 | 종류 | 영향받는 지킬 기능 | 함께 풀어야 하는 것 |
|---|---|---|---|---|
| P-01 | Django · Wagtail · 하위 패키지 고정판이 8.1과 맞지 않는다 | 막음 | 전부 | P-02 · P-03 · P-04 · P-05 · P-06 |
| P-02 | Python 3.9 · 3.10 환경 (Docker · runtime · .venv) | 막음 | 전부 | P-01 |
| P-03 | `wagtail.core` · `edit_handlers` · 제거된 패널 이름 (모델 + 마이그레이션 8개) | 막음 | 전부 | P-01 · P-04 · P-07 · P-11 |
| P-04 | `wagtail.contrib.modeladmin` 제거 | 막음 | (편집기 메뉴) | P-03 |
| P-05 | `django-debug-toolbar` 3.x가 Django 6에서 실패 | 막음 | 전부 | P-01 · P-08 |
| P-06 | `wagtailfontawesome`이 Wagtail 8.1에서 실패 + 아이콘 | 막음 · 깨짐 | 메뉴(푸터 · 경로 표시) | P-01 · P-03 |
| P-07 | `Query` 이동 — 검색 화면과 검색어 기록 | 막음 · 깨짐 | 검색 | P-03 · P-12 |
| P-08 | 운영의 정적 파일 · 이미지 저장 설정이 조용히 꺼진다 | 깨짐(높음) | 운영의 모든 화면 | P-01 · P-05 |
| P-09 | 운영 검색(Elasticsearch 5)이 8.1에 없다 | 막음(운영) | 검색(운영) | P-10 |
| P-10 | `bread` 검색에서 Bagel이 빠진다 | 깨짐(중간) | 검색 | P-07 · P-09 |
| P-11 | 새 마이그레이션 2개가 필요하다 | 깨짐(CI) | 문의 · 블로그 태그 | P-03 |
| P-12 | 픽스처 적재(`load_initial_data`)가 실패할 것으로 보인다 | 막음(새 환경) | 데이터 | P-03 · P-07 |

묶음
- **기동 전제** — P-01 · P-02 · P-03 · P-04 · P-05 · P-06: 하나라도 남아 있으면 `manage.py check`가 끝나지 않는다. 서로 얽혀 있어 함께 풀어야 확인이 된다.
- **검색** — P-07 · P-09 · P-10 · P-12: 같은 `Query`와 검색 엔진 문제에서 나온다.
- **운영** — P-05 · P-08 · P-09: 운영 설정(`settings/production.py`)에서만 드러난다.

---

## P-01. Django · Wagtail · 하위 패키지 고정판이 8.1과 맞지 않는다
- **종류**: 막음
- **keep.md · request.md**: 전부
- **근거**
  - `requirements/base.txt:1`(`Django>=4.0,<4.1`), `:3`(`wagtail>=2.16,<2.17`). 설치된 판은 Django 4.0.10, wagtail 2.16.3 (`py -3.12 ..\setup\kituv.py pip list -p .venv`).
  - Wagtail 8.1.1은 `Django>=5.2`, `Python>=3.11`, `django-modelcluster>=6.5,<7`, `django-taggit>=5,<7`, `django-treebeard>=4.8,<6`, `djangorestframework>=3.18,<4`, `django-filter>=23.3`, `modelsearch>=1.3.2,<1.4` 등을 요구한다(8.1.1 패키지 `METADATA:30-52`). 설치된 판은 modelcluster 5.3, taggit 2.1.0, treebeard 4.7.1, DRF 3.15.1, django-filter 21.1이라 모두 범위 밖이다.
  - pip 해석 결과(`gap.md` 1번 표 1행): `Cannot install wagtail<2.17 and >=2.16 and wagtail==8.1.1 … conflicting dependencies`.
  - 문서: Wagtail 업그레이드 지원 표에서 8.1은 Django 5.2 · 6.0 · 6.1, Python 3.11~3.15.
- **완료 상태**: `requirements`가 Django 6.x와 wagtail 8.1.x를 허용하고, 설치가 충돌 없이 끝나며, 설치된 판이 그 판이다. 하위 패키지(modelcluster · taggit · treebeard · DRF · django-filter)가 위 범위 안에 있다.
- **직접 해 볼 확인**
  1. `py -3.12 ..\setup\kituv.py pip list -p .venv` — django 6.x, wagtail 8.1.x, django-modelcluster ≥ 6.5, django-taggit 5~6, django-treebeard ≥ 4.8, djangorestframework ≥ 3.18인지 본다.
  2. 설치 단계에 `conflicting dependencies` 메시지가 없는지 본다.
- **얽힘**: 다른 모든 문제의 선행 조건이다. P-02(Python 버전)와 같이 바꿔야 설치된다.
- 올림 [ ]

## P-02. Python 3.9 · 3.10 환경 (Docker · runtime · .venv)
- **종류**: 막음
- **keep.md · request.md**: 전부
- **근거**
  - `Dockerfile:1`(`python:3.9-slim`), `:33`(`python3.9 -m venv`), `runtime.txt:1`(`python-3.10.2`), `.venv/pyvenv.cfg`(`version_info = 3.10`).
  - Wagtail 8.1.1은 `Python>=3.11`(`METADATA:30`), Django 6.0은 Python 3.12 이상(Django 6.0 노트).
- **완료 상태**: `Dockerfile` · `runtime.txt` · `.venv`가 모두 3.12이고, 그 환경에서 P-01의 판들이 설치된다.
- **직접 해 볼 확인**
  1. `.venv\Scripts\python.exe --version` → `Python 3.12.x`.
  2. `runtime.txt` · `Dockerfile`의 파이썬 줄이 3.12인지 본다.
  3. (Docker를 쓴다면) 이미지 빌드가 끝나는지 본다. 시스템 패키지 이름(`libpcre3` · `mime-support` 등, `Dockerfile:9-14,27-32`)이 새 기본 이미지에 있는지는 확인하지 못했다(추측).
- **얽힘**: P-01과 함께.
- 올림 [ ]

## P-03. `wagtail.core` · `edit_handlers` · 제거된 패널 이름 (모델 + 마이그레이션 8개)
- **종류**: 막음
- **keep.md · request.md**: 전부(앱이 뜨지 않는다)
- **근거**
  - `wagtail.core`: `settings/base.py:60`, `urls.py:9`, `base/blocks.py:3`, `search/views.py:5`, `base/templatetags/navigation_tags.py:3`, `base/management/commands/load_initial_data.py:8`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9,11`. 마이그레이션 8개도 `import wagtail.core.*`를 한다(`base 0001·0002`, `blog 0001·0003`, `breads 0001·0003`, `locations 0001·0003`).
  - `wagtail.admin.edit_handlers`: `base/models.py:8`, `blog/models.py:13`, `breads/models.py:7`, `locations/models.py:10`. 제거된 패널 이름: `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel`(`base/models.py:19`, `blog/models.py:16,18`, `breads/models.py:14`, `locations/models.py:13` 등 사용 24곳). `PageChooserPanel`은 8.1에 남아 있으나 import 경로가 바뀐다.
  - 문서: `wagtail.core`와 `edit_handlers`는 Wagtail 3.0에서 이름이 바뀌고 5.0에서 제거됐다. 세 패널은 5.0에서 제거됐다(5.0 릴리스 노트).
  - 실행으로 확인: 이전 점검에서 `ModuleNotFoundError: No module named 'wagtail.core'`.
- **완료 상태**: 저장소에 `wagtail.core` · `edit_handlers` · 제거된 세 패널 이름이 남아 있지 않고, 마이그레이션도 새 경로를 쓰며, `manage.py check`가 오류 없이 끝난다.
- **직접 해 볼 확인**
  1. `git grep -n -E "wagtail\.core|edit_handlers|StreamFieldPanel|ImageChooserPanel|SnippetChooserPanel" -- bakerydemo` → 결과 0건.
  2. `.venv\Scripts\python.exe manage.py check` → `System check identified no issues`(또는 경고만).
- **얽힘**: P-01이 먼저 되어야 확인할 수 있다. P-04 · P-06과 같은 `INSTALLED_APPS`를 고치고, P-11(새 마이그레이션)은 이 작업 뒤에 해야 한다.
- 올림 [ ]

## P-04. `wagtail.contrib.modeladmin` 제거
- **종류**: 막음 (방문자 화면이 아니라 편집기 메뉴와 기동)
- **keep.md · request.md**: 직접 해당하는 줄 없음. 다만 앱이 뜨지 않는다.
- **근거**
  - `settings/base.py:57`, `base/wagtail_hooks.py:1-2,48-49`(`modeladmin_register(BreadModelAdminGroup)`, `modeladmin_register(BakeryModelAdminGroup)`).
  - 문서: Wagtail 6.0에서 제거, 외부 패키지 `wagtail-modeladmin`으로 이전(6.0 노트).
  - 실행으로 확인: 이전 점검에서 `ModuleNotFoundError: No module named 'wagtail.contrib.modeladmin'`.
  - 편집 대상 5개(빵 종류 · 원산지 · 재료 · 저자 · 푸터 문구)는 이미 `@register_snippet`으로 스니펫에 등록돼 있다(`breads/models.py:19,40,62`, `base/models.py:26,85`). `wagtail_hooks.py`는 이것들을 "Bread Categories" · "Bakery Misc" 메뉴로 묶는 역할이다.
- **완료 상태**: `wagtail.contrib.modeladmin` 참조가 저장소에 없고, 편집기에서 위 5개 항목을 열고 수정할 수 있다. 외부 패키지로 유지할지, 스니펫 메뉴로 갈지는 고를 일이다.
- **직접 해 볼 확인**
  1. `git grep -n "modeladmin" -- bakerydemo requirements` → 의도한 것만 남는다.
  2. `/admin/`에 로그인해 빵 종류 · 원산지 · 재료 · 저자 · 푸터 문구를 열 수 있는지 본다.
- **얽힘**: P-03과 같은 파일(`settings/base.py`)을 고친다.
- 올림 [ ]

## P-05. `django-debug-toolbar` 3.x가 Django 6에서 실패
- **종류**: 막음
- **keep.md · request.md**: 전부
- **근거**
  - `requirements/base.txt:5`(`django-debug-toolbar>=3.2,<4`, 설치 3.8.1), `settings/base.py:66,78`, `urls.py:5,24`(`path('__debug__/', include(debug_toolbar.urls))`이 `DEBUG`와 무관하게 등록된다).
  - 이전 점검 실행: `debug_toolbar/panels/staticfiles.py:6 ImportError: cannot import name 'get_storage_class' from 'django.core.files.storage'`. 9.0.0에서는 통과했다.
  - 문서: Django 5.1 노트 "The `django.core.files.storage.get_storage_class()` function is removed."
- **완료 상태**: Django 6.x에서 개발 · 운영 설정 모두 `manage.py check`와 `runserver`가 오류 없이 뜬다.
- **직접 해 볼 확인**
  1. `.venv\Scripts\python.exe manage.py check`.
  2. 운영 설정으로도 `check`: `$env:DJANGO_SETTINGS_MODULE="bakerydemo.settings.production"; $env:DATABASE_URL="sqlite:///x"; .venv\Scripts\python.exe manage.py check`(운영 패키지가 설치된 환경에서).
- **얽힘**: P-01과 함께. `urls.py:24` 때문에 운영 기동에도 영향이 있어 P-08과 같이 본다.
- 올림 [ ]

## P-06. `wagtailfontawesome`이 Wagtail 8.1에서 실패 + 아이콘
- **종류**: 막음 · 깨짐
- **keep.md · request.md**: 메뉴 절의 "푸터에 … 외부 링크 3개가 나온다", "홈이 아닌 화면에는 경로 표시"
- **근거**
  - `requirements/base.txt:4`(`wagtailfontawesome>=1.1.3,<1.2`, 설치 1.1.4), `settings/base.py:65`, `templates/includes/head.html:30-31`(`{% load wagtailfontawesome %}`, `{% fontawesome_css %}`).
  - 이전 점검 실행: 최신 1.2.1도 `wagtail_hooks.py:11,13`에서 `wagtail.core.hooks`를 import하다 `ModuleNotFoundError: No module named 'wagtail.wagtailcore'`. 문서: `wagtail.core`는 5.0에서 제거.
  - 푸터의 외부 링크 3개는 글자 없이 아이콘만 들어 있다(`templates/includes/footer.html:9-27`, `fa fa-github` · `fa-twitter` · `fa-link`). 경로 표시의 집 아이콘은 `templates/tags/breadcrumbs.html:11`(`fa fa-home`)이다. 아이콘 CSS를 이 패키지가 낸다.
- **완료 상태**: 앱이 이 패키지 없이(또는 호환되는 대체로) 뜨고, 푸터 링크 3개와 경로 표시의 집 아이콘이 이전과 같이 보인다.
- **직접 해 볼 확인**
  1. `.venv\Scripts\python.exe manage.py check` 통과.
  2. 개발 서버에서 `/about/` 같은 안쪽 화면을 열어 경로 표시 맨 앞에 집 아이콘이, 푸터에 동그라미 안 아이콘 3개가 보이는지 본다. 그 링크 3개를 눌러 GitHub · 트위터 · wagtail.org로 가는지 본다.
- **얽힘**: P-01 · P-03과 함께. `head.html`(템플릿)과 `settings/base.py`(앱 목록)를 같이 고친다.
- 올림 [ ]

## P-07. `Query` 이동 — 검색 화면과 검색어 기록
- **종류**: 막음 · 깨짐
- **keep.md · request.md**: 검색 절 전체(특히 "검색할 때마다 그 검색어와 하루 조회 수가 기록된다")
- **근거**
  - `search/views.py:6`(`from wagtail.search.models import Query`), `:38-41`(`Query.get`, `add_hit`). `urls.py:5`가 이 모듈을 읽으므로 import 실패는 전체 기동을 막는다.
  - 8.1의 `wagtail/search/models.py`에는 `IndexEntry`뿐이고, `Query`는 `wagtail/contrib/search_promotions/models.py:12`에 있다. 문서: Wagtail 5.0에서 이동, `INSTALLED_APPS`에 `wagtail.contrib.search_promotions` 필요, 기존 일 조회 수는 `copy_daily_hits_from_wagtailsearch`로 옮긴다(5.0 노트).
  - 이전 점검: 마이그레이션 `wagtailsearchpromotions.0004_copy_queries`가 오류 없이 돌았다. 기존 기록이 실제로 이어지는지는 보지 않았다.
- **완료 상태**: `/search/`가 오류 없이 나오고, 검색할 때마다 검색어(소문자)와 하루 조회 수가 쌓이며, 기존 검색어 3건(`chocolate` · `london` · `circus`)이 남아 있다.
- **직접 해 볼 확인**
  1. `/search/?q=yeast`를 열어 "Blog post: Tracking Wild Yeast" 1건이 나오는지 본다.
  2. 검색 전후로 검색어 목록의 건수가 늘고 `yeast`가 추가됐는지 본다(예: `bakerydemodb`에서 `select query_string from wagtailsearchpromotions_query;`).
  3. 목록에 `chocolate` · `london` · `circus`가 남아 있는지 본다.
- **얽힘**: P-03(같은 이름 바꾸기), P-12(픽스처가 이전 모델 이름을 쓴다).
- 올림 [ ]

## P-08. 운영의 정적 파일 · 이미지 저장 설정이 조용히 꺼진다
- **종류**: 깨짐(높음). 오류 없이 무시된다.
- **keep.md · request.md**: 운영의 모든 화면(스타일 · 이미지), 데이터의 "이미지가 그대로"
- **근거**
  - `settings/production.py:92`(`STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'`), `:101`(`DEFAULT_FILE_STORAGE` S3), `:110`(`DEFAULT_FILE_STORAGE` GCS).
  - 문서: 두 설정은 Django 5.1에서 제거됐다(5.1 노트), 대체는 `STORAGES`(4.2).
  - 이전 점검 실행: 운영 설정을 Django 6에서 읽자 `STORAGES.staticfiles = StaticFilesStorage`, `STORAGES.default = FileSystemStorage`(WhiteNoise와 S3 · GCS가 빠짐).
  - 같은 줄에서 쓰는 `django-storages`(`requirements/production.txt:9`, `>=1.8,<1.9`)는 Django 6에서 `ImportError: cannot import name 'force_text'`로 import부터 실패했다(이전 점검 실행).
- **완료 상태**: 운영 설정에서 `settings.STORAGES`가 WhiteNoise · S3 · GCS를 가리키고, `django-storages`가 Django 6에서 import되며, 운영에서 정적 파일과 올린 이미지 주소가 이전과 같다.
- **직접 해 볼 확인**
  1. 운영 패키지가 설치된 환경에서 `$env:DJANGO_SETTINGS_MODULE="bakerydemo.settings.production"; $env:DATABASE_URL="sqlite:///x"; .venv\Scripts\python.exe -c "import django; django.setup(); from django.conf import settings; print(settings.STORAGES)"` → `staticfiles`가 WhiteNoise, `default`가 쓰는 저장소(S3 · GCS)로 나온다.
  2. `collectstatic` 후 운영 화면을 열어 스타일과 이미지가 나오는지 본다.
- **얽힘**: P-01(패키지 판), P-05(운영 `urls.py`).
- 올림 [ ]

## P-09. 운영 검색(Elasticsearch 5)이 8.1에 없다
- **종류**: 막음(운영)
- **keep.md · request.md**: 검색 절(운영 환경)
- **근거**
  - `requirements/production.txt:2`(`elasticsearch==5.5.3`), `settings/production.py:51`(`from elasticsearch import RequestsHttpConnection`), `:54`(`'BACKEND': 'wagtail.search.backends.elasticsearch5'`). `search/views.py:19-24`는 운영에서 ES일 때 모든 공개 페이지를 검색한다.
  - 8.1의 `wagtail/search/backends/`에는 `elasticsearch7/8/9`, `opensearch2/3`만 있다. 문서: Wagtail 6.0에서 Elasticsearch 5 · 6 백엔드 제거.
  - 저장소에는 운영 ES 서버의 판이 적혀 있지 않다(추측: 7 이상으로 올려야 하는지는 서버 판에 달렸다).
- **완료 상태**: 운영 검색이 8.1이 지원하는 백엔드로 동작하고, `keep.md` 검색 절의 줄이 운영에서도 같은 결과를 낸다.
- **직접 해 볼 확인**: ES를 붙인 환경에서 `/search/?q=yeast`, `?q=bread`, `?q=iceland`, `?q=london`을 열어 `keep.md` 검색 절과 같은지 본다.
- **얽힘**: P-10(결과 차이)과 같은 화면이다. P-01(패키지 판).
- 올림 [ ]

## P-10. `bread` 검색에서 Bagel이 빠진다
- **종류**: 깨짐(중간)
- **keep.md · request.md**: 검색 절("`bread` → 빵 2건(Bagel · Black bread)과 글 4건")
- **근거**
  - `search/views.py:19-31`(개발 · DB 검색은 글 · 빵 · 매장을 따로 검색한다).
  - 이전 점검 실행: 지금 버전은 빵 2건 + 글 4건, 8.1 복사본은 빵 1건(Black bread) + 글 4건. `update_index`를 돌린 뒤에도 같다. `yeast` · `iceland` · `london` · `bagel` · `Reykjavik` · 빈 검색은 같았다.
  - 원인은 확정하지 못했다(추측: 8.1의 DB 검색 엔진이 `modelsearch`로 바뀐 것). 공식 노트에 `modelsearch`나 DB 검색 변경은 적혀 있지 않았다.
- **완료 상태**: `keep.md` 검색 절의 모든 줄이 이전과 같다. 특히 `bread`가 Bagel과 Black bread를 모두 낸다.
- **직접 해 볼 확인**: 올린 뒤 `update_index`를 돌리고 `/search/?q=bread`, `?q=bagel`, `?q=iceland`, `?q=london`, `?q=zzzzqq`, `/search/`를 열어 `keep.md` 검색 절과 하나씩 맞춰 본다.
- **얽힘**: P-07(`Query`), P-09(운영 검색).
- 올림 [ ]

## P-11. 새 마이그레이션 2개가 필요하다
- **종류**: 깨짐(CI · 배포)
- **keep.md · request.md**: 문의(문의 폼 필드), 블로그(태그)
- **근거**
  - 이전 점검 실행의 `makemigrations --check` 출력: `base 0007`(`formfield` choices · default_value, `formpage` from_address · to_address)과 `blog 0004`(`blogpagetag.tag`).
  - `.travis.yml:24`가 `manage.py makemigrations --check`를 돌리고, `docker-entrypoint.sh:12`가 `migrate --noinput`을 돌린다.
- **완료 상태**: `makemigrations --check --dry-run`이 "No changes detected"로 끝나고, 기존 DB 사본에 `migrate`가 오류 없이 끝난다.
- **직접 해 볼 확인**
  1. `.venv\Scripts\python.exe manage.py makemigrations --check --dry-run` → 종료 0.
  2. 원본 DB를 건드리지 않도록 `bakerydemodb`를 복사해 둔 저장소 복사본에서 `.venv\Scripts\python.exe manage.py migrate`.
  3. `/contact-us/`에서 문의를 보내 감사 화면이 뜨는지, `/blog/tags/yeast/`가 글 3개를 내는지 본다.
- **얽힘**: P-03(import 정리)이 끝난 뒤에야 의미 있는 결과가 나온다.
- 올림 [ ]

## P-12. 픽스처 적재(`load_initial_data`)가 실패할 것으로 보인다 (추측)
- **종류**: 막음(새 환경 구축 · CI). `gap.md`에 없던 줄이다.
- **keep.md · request.md**: 데이터 절("DB의 페이지와 이미지가 그대로다")을 새 환경에서 다시 만들 때
- **근거**
  - `base/fixtures/bakerydemo.json`에 `wagtailsearch.query` 3건과 `wagtailsearch.querydailyhits` 3건이 들어 있다. 8.1의 `wagtail/search/models.py`에는 `IndexEntry`뿐이고 `Query` · `QueryDailyHits`는 `wagtail/contrib/search_promotions/models.py`(앱 `wagtailsearchpromotions`)에 있다.
  - 적재를 부르는 곳: `base/management/commands/load_initial_data.py:41`, `docker-entrypoint.sh:16`, `.travis.yml:25`, `readme.md:95`, `vagrant/provision.sh:62`.
  - 추측: 이 모델 이름으로 `loaddata`가 `DeserializationError`를 낼 것이다. 코드를 읽고 판단했을 뿐 실제로 적재해 보지 않았다.
  - 픽스처의 페이지 필드 20개는 모두 8.1 소스에서 찾았다(`go_live_at` 등은 `wagtail/models/draft_state.py`). 이미지 · 컬렉션 · 사이트 · 제출 모델의 필드는 대조하지 못했다.
- **완료 상태**: 빈 DB에서 `migrate`와 `load_initial_data`가 오류 없이 끝나고, `keep.md` 데이터 절의 개수(페이지 31 · 이미지 37 · 태그 13 · 빵 종류 18 · 원산지 25 · 영업시간 42)가 나온다.
- **직접 해 볼 확인**: 저장소 복사본에서 `bakerydemodb`를 지운 채 `.venv\Scripts\python.exe manage.py migrate`, `manage.py load_initial_data`를 차례로 돌린 뒤 `/`와 `/blog/`를 열어 본다. 개수는 `sqlite3`로 `select count(*) from wagtailcore_page;`(31)와 `wagtailimages_image`(37)로 본다.
- **얽힘**: P-07(`Query` 이동), P-03.
- 올림 [ ]

---

## 올리지 않은 줄 (이유 한 줄)

- `BASE_URL` → `WAGTAILADMIN_BASE_URL` 경고(`settings/dev.py:8`, `settings/production.py:34`): 경고일 뿐이고 `keep.md` 줄에 영향이 있다는 근거가 없다(편집기 알림 메일 링크는 추측).
- 올린 뒤 `update_index` 실행: 절차 하나이고 문제가 아니다. P-10의 확인에 들어 있다.
- `USE_L10N` 제거 · `DEFAULT_AUTO_FIELD` 기본값 변경(`settings/base.py:91,152,154`): 설정이 명시돼 있어 영향이 없고, 이전 점검에서 날짜 · 시각 표기가 같았다.
- 홈 · 블로그 · 빵 · 매장 · 갤러리 · 소개 화면과 열림/닫힘 문구: 이름만 바꾼 복사본에서 지금과 같았다(깨질 근거 없음). 기동 문제(P-01~P-06)가 풀리면 `keep.md`로 다시 확인할 뿐이다.
- 문의(필드 · 오류 · 감사 화면 · 저장 · 메일): 같은 이유로 동일했다.
- 외부 연동 API 응답(`api.py:12-14`): 8.1에서 13개 요청이 모두 같았다. 다만 8.1 노트에 "From Wagtail 8.2, using the built-in v2 API will raise deprecation warnings, to be removed … in version 9.0"이 있다. 8.1에 멈추면 문제가 아니고, 그 이상으로 올릴 때 다시 따진다(`gap.md`에 없던 정보).
- 기존 DB 올리기: 사본에 `migrate`가 2.16에서 8.1까지 오류 없이 끝났고 개수도 같았다. 공식 문서가 권하는 "한 판씩 경유"는 방식의 선택이라 막는 근거가 아니다.
- Bootstrap 3.3.7 · jQuery 1.12.4와 ☰ 메뉴: 저장소 안의 정적 파일이라 Wagtail · Django와 무관하다. 새 환경에서 ☰를 눌러 보는 확인은 남아 있으나 깨질 근거는 없다(추측).
- 그 밖의 운영 패키지(`whitenoise` · `dj-database-url` · `django-redis` · `django_cache_url` · `boto3` · `google-cloud-storage` · `aws-requests-auth` · `psycopg2` · `uwsgi`): 앞의 일부는 import만 확인했고 동작은 확인하지 못했다. 막는 근거가 없다(추측). 운영에서 쓰는 것만 골라 확인할 일이다.
- Docker 시스템 패키지 · uwsgi 빌드(`Dockerfile:9-14,27-32`): 실행하지 않았다(추측). 이 Windows에서는 uwsgi 빌드가 실패했으나 환경 탓인지 판 탓인지 가르지 못했다.
- 편집 화면(`/admin/`) · 편집 바: 열어 보지 않았고 방문자 화면이 아니다(추측). 편집 메뉴 일부는 P-04에 들어 있다.
- Google 지도 키(`settings/base.py:176`, `templates/locations/location_page.html:109`): 업그레이드와 무관하다. 키가 지금도 유효한지는 알 수 없다.
- 이미지 화질(Willow · Pillow 판 변경): 파일 내용을 비교하지 못했다(추측).
- 사이트맵 로케일 · 리다이렉트 자동 생성 변경(Wagtail 8.1 노트): 지금 로케일이 `en` 하나이고 리다이렉트가 0건이라 영향이 없다.
- 하위 패키지 판(taggit · modelcluster 등): P-01에 포함했다.
