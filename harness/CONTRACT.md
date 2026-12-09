# 검증 기준 — Wagtail 8.1 · Django 6 · Python 3.12로 올리기

- 검증 기준 = 올리기 전후에 바뀌면 안 되는 기능과, 「올렸다」고 볼 조건과, 고칠 수 있는 범위의 목록이다.
- 요청: `notes/request.md` · 지킬 기능: `notes/keep.md` · 문제: `notes/problems.md` · 규칙: `CLAUDE.md`
- 테스트가 「맞다」고 볼 값은 업무 규칙으로 계산한 값이 아니라 **2022년 원본이 실제로 낸 출력**이다. 기대값은 `tests/expected/`에 사람이 둔다. 앱이 도는 동안 낸 값으로 만들지 않는다.
- 이 문서는 초안이다. 사람이 읽고 정한 뒤에 쓴다. 「(사람이 정한다)」로 적은 칸은 채우지 않았다.

## 목표

- 목표 판: **Wagtail 8.1 · Django 6 · Python 3.12**. 목표 판으로 한 번에 올린다(중간 판을 거치지 않는다). 근거: `CLAUDE.md` 「공통 규칙」 · `notes/request.md`.
- 지금 판(원본): Python 3.10 · Django 4.0.10 · Wagtail 2.16.3. 근거: `.venv/pyvenv.cfg`(`version_info = 3.10`), `.venv/Lib/site-packages/Django-4.0.10.dist-info` · `wagtail-2.16.3.dist-info`.
- 원본 코드는 git 첫 커밋 `e6ce35a`(bakerydemo `64a1021`, 2022-04-11 그대로)다.

## 유지할 기능

번호는 「기능 한 줄 → 테스트 → 기대값 파일」을 잇는 고리다. 줄의 상세는 `notes/keep.md`의 절에 있다. 기대값 파일은 아직 없다(`tests/` 폴더가 없다) — 사람이 둔다.

| 번호 | 지킬 기능 | 적혀 있는 곳 | 확인하는 쪽 | 기대값 파일 |
|---|---|---|---|---|
| K1 | 메뉴: 홈과 위 메뉴(여섯 항목)로 모든 화면에 간다. 경로 표시 · 푸터 링크 3개 · 좁은 화면(400px)의 ☰ 단추 | `request.md` 메뉴 줄, `keep.md` 「메뉴」 | 테스트(메뉴 · 경로 표시 · 푸터), 사람(☰ 단추 · 아이콘 — 브라우저) | (사람이 정한다) |
| K2 | 블로그: 글 6개가 게시일 최신순, 태그 8개, 태그를 누르면 그 태그의 글만, 없는 태그는 안내와 함께 목록으로 | `request.md` 블로그 줄, `keep.md` 「블로그」 | 테스트 | (사람이 정한다) |
| K3 | 빵: 11개 목록, 빵마다 원산지와 종류 | `request.md` 빵 줄, `keep.md` 「빵」 | 테스트 | (사람이 정한다) |
| K4 | 매장: 6곳 제목순, 영업시간, 영업 상태 문구(열림 · 닫힘) | `request.md` 매장 줄, `keep.md` 「매장」 | 테스트(시각을 바꿔 4개 시각) | (사람이 정한다) |
| K5 | 검색: 맞는 글 · 빵 · 매장이 나온다, 결과 없음 · 빈 검색 문구, 검색어 기록 | `request.md` 검색 줄, `keep.md` 「검색」 | 테스트 | (사람이 정한다) |
| K6 | 문의: 필드 5개 · 오류 · 감사 화면 · 저장 · 메일 | `request.md` 문의 줄, `keep.md` 「문의」 | 테스트 | (사람이 정한다) |
| K7 | 외부 연동 API: `/api/v2/pages/` 응답의 항목 이름과 값(그리고 images · documents · 질의 · 오류 메시지) | `request.md` API 줄, `keep.md` 「외부 연동 API」 | 테스트(응답 JSON 비교) | (사람이 정한다) |
| K8 | 데이터: DB의 페이지(31개) · 이미지(37개)와 함께 보존할 개수 | `request.md` 데이터 줄, `keep.md` 「데이터」 | 테스트(개수), 사람(화면) | (사람이 정한다) |
| K9 | 홈 · 갤러리 · 소개 화면 | `keep.md` 「홈」 · 「갤러리 · 소개」(`request.md`에는 없다) | 테스트 | (사람이 정한다) |

## 완료 기준

「올렸다」는 아래가 모두 맞을 때다. 하나라도 비면 끝이 아니다. 검사 출력의 요약 줄을 그대로 보고에 붙인다.

| 번호 | 완료 기준 | 확인하는 방법 | 통과 조건 |
|---|---|---|---|
| C1 | 판 | 새 가상환경의 설치 목록(`py -3.12 ..\setup\kituv.py pip list -p <새 가상환경>`) | Python 3.12.x, Django 6.x, wagtail 8.1.x, django-modelcluster ≥ 6.5, django-taggit 5~6, django-treebeard ≥ 4.8, djangorestframework ≥ 3.18. 새 가상환경의 이름은 (사람이 정한다) |
| C2 | Django 점검 | `manage.py check` | `System check identified no issues`. 경고가 남으면 어느 경고인지 이름을 보고에 적는다 |
| C3 | 마이그레이션 | `manage.py makemigrations --check --dry-run` | 종료 코드 0, `No changes detected` |
| C4 | 테스트 | `manage.py test` | 실행된 테스트 수가 1 이상이고 `notes/keep.md`의 기능 줄마다 테스트가 있다. 전부 `OK`, 실패 · 오류 · 건너뜀 0. **`Ran 0 tests`는 통과로 보지 않는다**(지금 이 저장소의 출력이 `Ran 0 tests … OK`다) |
| C5 | 기대값 | `git diff --stat <기대값 커밋> -- tests/expected` | 출력이 비어 있다. `<기대값 커밋>`은 (사람이 정한다) |
| C6 | 원본 DB | `bakerydemodb`의 SHA256 | `0752f8fc36403bed7dcd6461856215c3a43b45edff62a12d1b63c190def2a8ff`(크기 1,232,896바이트). 이 대화의 점검이 끝난 뒤에 잰 값이다. 올리는 일은 DB 사본에서 한다 |
| C7 | 올린 DB의 내용 | 올린 DB 사본의 개수 조회 | 페이지 31 · 이미지 37 · 태그 13 · 빵 종류 18 · 원산지 25 · 재료 5 · 영업시간 42 · 저자 4 · 컬렉션 4 · 제출된 문의 1 |
| C8 | 화면 | `notes/keep.md`의 줄을 사람이 화면에서 본다 | 특히 ☰ 단추 · 푸터와 경로 표시의 아이콘 · 지도 · `bread` 검색에 Bagel |
| C9 | 변경 범위 | `git diff --name-only <기대값 커밋>` | 아래 「고칠 파일」 안에만 있다 |
| C10 | 커밋에 낄 것 | `git status --short` · `git diff --cached --name-only` | `.venv*` · `bakerydemodb` · `.claude/settings.local.json` · `bakerydemo/collect_static/` · `bakerydemo/media/` · `bakerydemo/settings/local.py`가 없다 |
| C11 | 고른 문제 | `notes/problems.md`에서 올리기로 고른 문제의 「완료 상태」 | 고른 문제마다 「직접 해 볼 확인」으로 확인했다. 확인하지 못한 것은 「추측」 |

## 변경 범위

### 고칠 파일 (후보)

`notes/problems.md`가 근거로 든 파일이다. 원인 분석(`analyze-cause`)이 문제마다 확정한다. 이 표에 없는 파일은 고치지 않는다.

| 파일 | 문제 | 권한(CLAUDE.md 「폴더」) |
|---|---|---|
| `requirements/base.txt` · `requirements/production.txt` | P-01 · P-05 · P-06 · P-08 · P-09 | 묻고 고친다 |
| `Dockerfile` · `runtime.txt` | P-02 | 규칙이 없다(알림) |
| `bakerydemo/settings/base.py` · `bakerydemo/settings/production.py` | P-03 · P-04 · P-06 · P-08 · P-09 | 규칙이 없다(알림) |
| `bakerydemo/urls.py` | P-03 · P-05 | 규칙이 없다(알림) |
| `bakerydemo/base/blocks.py` · `base/models.py` · `base/templatetags/navigation_tags.py` · `base/management/commands/load_initial_data.py` | P-03 · P-07 | 규칙이 없다(알림) |
| `bakerydemo/blog/models.py` · `breads/models.py` · `locations/models.py` · `search/views.py` | P-03 · P-07 | 규칙이 없다(알림) |
| `bakerydemo/*/migrations/` — `base 0001·0002`, `blog 0001·0003`, `breads 0001·0003`, `locations 0001·0003`, 새로 만들 `base 0007` · `blog 0004` | P-03 · P-11 | 규칙이 없다(알림) |
| `bakerydemo/base/wagtail_hooks.py` | P-04 | 규칙이 없다(알림) |
| `bakerydemo/templates/includes/head.html` | P-06 | 규칙이 없다(알림) |
| `bakerydemo/base/fixtures/bakerydemo.json` (모델 이름만) | P-12 | 규칙이 없다(알림) |

### 고치지 않을 파일

| 파일 | 이유 | 근거 |
|---|---|---|
| `tests/expected/**` | 기대값(2022년 원본의 출력) | `CLAUDE.md` 「폴더」 |
| 만든 뒤의 테스트 파일 | 테스트가 실패하면 테스트와 기대값은 두고 멈춘다 | `CLAUDE.md` 「공통 규칙」 |
| `.claude/**` | 묻고 고친다 | `CLAUDE.md` 「폴더」 |
| `.venv/` (원본 가상환경) | 원본 출력과 지금 판의 기준이 들어 있다. 올릴 때는 새 가상환경을 쓴다 | 이 점검 요청(`CLAUDE.md`에는 이 규칙이 없다) |
| `bakerydemodb` (실제 DB) | 원본 데이터. 올릴 때는 사본을 쓴다 | 이 점검 요청(`CLAUDE.md`에는 이 규칙이 없다) |
| `bakerydemo/media/` | 원본 이미지 | 제안(`CLAUDE.md`에는 이 규칙이 없다) |
| 문제 기록에 없는 파일 (`vagrant/` · `docker-compose.yml` · `app.json` · `Procfile` · `.gitpod.*` 등) | 이번 올리기와 무관하다 | 제안 |
| `harness/CONTRACT.md` | 사람이 승인한 뒤에는 고치지 않는다 | 제안(`CLAUDE.md`에는 이 규칙이 없다) |

## 하지 말 것

- `git commit` · `git tag` · `git push` · `git reset --hard` · `git clean` (`CLAUDE.md` 「공통 규칙」, `.claude/settings.json`의 deny).
- `tests/expected/`를 명령(`cp` · `Set-Content` · 스크립트 등)으로 쓰는 일.
- 원본 `.venv`에 패키지를 설치하거나 지우는 일, 원본 `bakerydemodb`에 쓰는 일(서버를 켜고 검색 · 문의를 보내는 일 포함).
