# zoohi's portfolio

정주희의 포트폴리오와 기술 블로그입니다.

**→ https://jhee0209.github.io**

| 페이지 | 볼 수 있는 것 |
|---|---|
| [Home](https://jhee0209.github.io/) | 한 줄 소개 · 최근 프로젝트 · 최근 글 |
| [Projects](https://jhee0209.github.io/projects/) | 팀 · 개인 프로젝트 4개. 프로젝트마다 구조도, 내가 맡은 부분, 문제 해결 과정 |
| [Tech Blog](https://jhee0209.github.io/blog/) | 프로젝트에서 마주친 문제와 해결 과정 |
| [About](https://jhee0209.github.io/about/) | 핵심역량 · Skills · 학력 · 자격증 |

## 프로젝트

| 프로젝트 | 기간 | 한 줄 소개 | 맡은 일 |
|---|---|---|---|
| [IssuRO](https://jhee0209.github.io/projects/issuro/) | 2026.12 · 개인 | 팀의 GitHub 이슈를 담당자별 지하철 노선도로 보여 주는 웹 서비스 | 기획 · 디자인 · 개발 |
| [LOCORI](https://jhee0209.github.io/projects/locori/) | 2026.11 – 12 · 5명 | 한 골목의 가게들이 함께 쓰는 예약 CRM | 코스 추천 · 쿠폰 · 시드 데이터 · API 계약 |
| [GRAVIT](https://jhee0209.github.io/projects/gravit/) | 2026.11 · 4명 | 팀 레포 활동을 3D 우주정거장 사무실로 보여 주는 팀 프로젝트용 LMS | 데이터 계층 · 진입 화면 · HUD |
| [Washed](https://jhee0209.github.io/projects/washed/) | 2026.09 · 4명 | 기숙사 공용 세탁기 원격 줄서기 · 자동 배정 서비스 | 프로젝트 통합 · 인증 · 알림 |

## 이 사이트는

- GitHub Pages + Jekyll로 만들었고, 레이아웃 · 스타일 · 스크립트는 직접 작성했습니다. 별도 프레임워크는 쓰지 않았습니다.
- `main`에 push하면 1~2분 뒤 사이트에 반영됩니다.

---

# 사이트 관리 메모

## 페이지 구성

| 주소 | 내용 | 파일 |
|---|---|---|
| `/` | 홈 (소개 · 최근 프로젝트 3개 · 최근 글) | `index.html` |
| `/projects/` | 프로젝트 목록 (전체 / 팀 / 개인 필터 · 검색 · 3열 카드 · 3개씩 페이지, 상태는 `?type=team&q=…&page=2`로 주소에 남음) | `projects.html` · `_includes/project-item.html` · `assets/css/projects.css` |
| `/projects/이름/` | 프로젝트 상세 | `_projects/이름.md` |
| `/blog/` | Tech Blog 목록 (프로젝트 필터 · 검색 · 2열 카드) | `blog.md` · `_layouts/blog.html` |
| 글 주소 `/YYYY/MM/DD/제목.html` | 글 (맨 위 요약 · 오른쪽 목차 · 이 글의 프로젝트 카드) | `_posts/` · `_layouts/post.html` |
| `/about/` | 자기소개 · 핵심역량 · Skills · 학력 · 자격증 | `about.md` |

## 프로젝트 추가하기

`_projects/` 폴더에 마크다운 파일 하나를 만들면 목록과 홈에 자동으로 붙는다. `type`에 따라 프로젝트 페이지의 「팀 프로젝트」 · 「개인 프로젝트」 탭에 나뉘어 들어가고, 홈의 「최근 프로젝트」에는 종류와 상관없이 시작일이 늦은 순서로 3개가 보인다. 기존 `_projects/locori.md`를 복사해서 고치는 게 가장 빠르다.

```yaml
---
title: 프로젝트 이름
type: personal                # team(팀 프로젝트) 또는 personal(개인 프로젝트)
order: 4                      # 표시 순서 (작을수록 앞)
start: 2027-01-05             # 시작일. 홈 「최근 프로젝트」는 이 날짜가 늦은 순서로 3개
summary: 한 줄 소개
period: 2027.01.05 – 01.20
team: 팀 이름 · 4명            # 개인 프로젝트면 이 줄을 지운다
role: 내 역할 한 줄
thumbnail: /assets/images/projects/이름-cover.jpg
accent: "#2F63B8"             # 포인트 색
tint: "#EAF1FB"               # 연한 배경 색
stack: [Java 21, Spring Boot]
links:
  - label: 서비스 바로가기
    url: https://...
    kind: live                # live 또는 code
  - label: GitHub 저장소
    url: https://github.com/...
    kind: code
files:                        # 발표 자료 (선택)
  - label: 발표 자료
    url: /assets/files/이름.pdf
metrics:                      # 상단 숫자 카드 (선택)
  - value: "20,001 → 1"
    label: 설명
highlights:                   # 목록 카드에 나오는 요약 3줄
  - ...
gallery:                      # 하단 이미지 (선택)
  - src: /assets/images/projects/이름-1.jpg
    caption: 설명
---

## 어떤 서비스인가요
본문은 마크다운으로 자유롭게 쓴다.
```

- 상세 페이지에서는 첫 번째 `##` 섹션까지만 보이고, 그다음 내용은 흐릿하게 조금만 보이다가 「전체 내용 보기」를 눌러야 펼쳐진다. 가장 먼저 보여 줄 내용을 첫 섹션에 쓴다.

- 이미지는 `assets/images/projects/`, PDF는 `assets/files/`에 넣는다.
- 파일 이름은 영문 소문자와 하이픈만 쓴다.

### 프로젝트 구조 — 한눈에 보기 (선택)

Front Matter에 `stack_flow:`와 `architecture:`를 둘 다 넣으면 상세 페이지 「프로젝트 구조」 카드에 탭 두 개가 생긴다. 처음에는 「한눈에 보기」(사용자 → 화면 → 서버 → DB 그림)가 보이고, 「기능별 · 내 담당」 탭에 아래 시스템 구조도가 나온다. 기술 로고는 `_data/tech_icons.yml`(Simple Icons)에서 가져온다.

```yaml
stack_flow:
  caption: 개발을 모르는 사람도 읽을 수 있는 한두 문장
  nodes:                         # 왼쪽부터 오른쪽으로
    - kind: 사용자
      en: User
      user: true                 # 사람 아이콘
      name: 손님 · 사장님
      sub: 웹 브라우저로 접속
    - kind: 서버
      en: Backend
      icons: [springboot, openjdk]   # _data/tech_icons.yml 키
      name: Spring Boot 4.1 · Java 21
      sub: 하는 일 한 줄
      host: Render 배포
      host_icon: render
      mine: true                 # 내가 맡은 칸 (빨간 점선)
  links: [HTTPS, "REST API"]     # 칸 사이 화살표 설명 (칸 수 - 1개)
  support_label: 개발 · 운영      # 아래 줄 제목 (기본값 개발 · 운영)
  support:
    - icon: githubactions        # 로고 대신 glyph: bell | lock | test 도 가능
      name: GitHub Actions
      sub: PR마다 자동 검사
```

새 로고가 필요하면 `npm i simple-icons` 후 그 아이콘의 `title` · `hex` · `path`를 `_data/tech_icons.yml`에 추가한다.

### 시스템 구조도 (선택)

프로젝트 Front Matter에 `architecture:`를 넣으면 상세 페이지 숫자 카드 아래에 「시스템 구조」가 나온다. 내가 구현한 칸은 빨간 점선, 일부 구현은 주황 점선으로 표시되고, 아래 「내가 구현한 영역」 카드와 연결된다. `_projects/locori.md`가 가장 완성된 예시다.

```yaml
architecture:
  caption: 구조 한두 줄 설명
  repo: https://github.com/owner/repo   # PR 번호 링크에 씀
  solo: true                           # 1인 프로젝트면 표시 대신 「기획부터 배포까지」
  layers:                              # 위에서 아래로 그린다
    - name: 서버
      host: Spring Boot · Java 21
      cols: 3                          # 한 줄에 놓을 칸 수
      nodes:
        - label: 쿠폰
          note: 가게 · 상인회 쿠폰
          id: coupon                   # 아래 카드와 연결할 이름
          mine: full                   # full(내 담당) · part(일부) · 비우면 팀원 담당
      link: Spring Data JPA            # 다음 층으로 가는 화살표 설명. 비우면 화살표 대신 구분선
  mine:                                # 「내가 구현한 영역」 카드
    - id: coupon
      title: 쿠폰
      part: false
      did:
        - 한 일과 수치 (**굵게** 가능)
      prs: [254, 367]
```

## 블로그 글 쓰기

**공부 기록(개념 정리 · 트러블슈팅)은 이 저장소가 아니라 [my-blog](https://github.com/JHee0209/my-blog)에 쓴다.**

이 Tech Blog에는 프로젝트를 하며 부딪힌 문제, 고른 방법, 결과처럼 포트폴리오로 보여 줄 글만 올린다.

- `_posts/YYYY-MM-DD-영문-제목.md`로 만든다. Front Matter 양식은 `CLAUDE.md`에 있다.
- `project:`(프로젝트 이름)로 목록의 프로젝트 탭이 자동으로 생기고, `topic:`이 「IssuRO / OAuth」처럼 프로젝트 옆에 붙는다.
- 썸네일은 `assets/images/blog/`에 넣고 `thumbnail:`으로 연결한다. 없으면 프로젝트 색 + 로고 칸이 대신 나온다.
- 목록은 최신순 2열, 한 페이지에 6개씩(7번째 글부터 페이지 번호). 검색은 제목 · 설명 · 기술 분류 · 태그에서 찾는다.
- 날짜는 한국 시간(`_config.yml`의 `timezone`) 기준이고, 지금보다 미래 시각으로 쓴 글은 빌드에서 빠진다.

## 그 밖에 고칠 곳

- About의 **Skills** 목록: `_data/skills.yml` (프로젝트를 만들면서 사용한 기술)
- 홈의 소개 문장, 타이핑 문구, 터미널 내용: `index.html`
- 상단 메뉴 · 로고 · 파비콘 태그 · 눈동자 스크립트: `_layouts/default.html` (사이트 전체 검색은 뺐다. `/search/`는 Tech Blog로 이동)
- Projects 제목 옆 손글씨 「zoohi's lab」: `_includes/zoohi-lab.html` (원본 SVG는 `assets/images/brand/`)
- 로고 SVG: `_includes/zoohi-wordmark.html`(모든 페이지 공통 손글씨 zoohi, 원본 `assets/images/brand/zoohi-logo.svg`). 파비콘만 웃는 oo 모양이다
- 파비콘: 루트의 `favicon.svg`가 원본이고, `favicon-16x16.png` · `favicon-32x32.png` · `favicon.ico` · `apple-touch-icon.png`는 이 SVG에서 만든 것이다. 바꾸면 `default.html`의 `?v=` 숫자를 올린다.
- 포트폴리오 화면 스타일: `assets/css/portfolio.css`, Tech Blog 목록: `assets/css/tech-blog.css`

## 로컬에서 미리 보기

```bash
bundle exec jekyll serve
# http://localhost:4000
```
