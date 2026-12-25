# JHee0209.github.io

zoohi's portfolio — 정주희의 포트폴리오와 기술 블로그입니다. → https://jhee0209.github.io

GitHub Pages가 Jekyll로 자동 빌드합니다. `main`에 push하면 1~2분 뒤 사이트에 반영됩니다.

## 페이지 구성

| 주소 | 내용 | 파일 |
|---|---|---|
| `/` | 홈 (소개 · 최근 프로젝트 3개 · 최근 글. 최근 글은 글이 있을 때만 나옴) | `index.html` |
| `/projects/` | 프로젝트 목록 (팀 / 개인 탭, `/projects/#personal`은 개인 탭) | `projects.html` |
| `/projects/이름/` | 프로젝트 상세 | `_projects/이름.md` |
| `/blog/` | Tech Blog — 포트폴리오용 글 (위: 영역 카드, 아래: 최신순 글 목록 + 영역 태그. 글이 없으면 「첫 글을 준비하고 있어요」) | `blog.md` · `_layouts/blog.html` |
| `/about/` | 자기소개 · Skills · GitHub | `about.md` |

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
  solo: true                           # 1인 프로젝트면 표시 대신 「전체 직접 구현」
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

**공부 기록(개념 정리 · 트러블슈팅)은 이 저장소가 아니라 [my-blog](https://github.com/JHee0209/my-blog)에 쓴다.** `/note` · `/trouble` · `/learn` 스킬도 그 저장소에 있다.

이 Tech Blog에는 프로젝트를 하며 고민한 문제, 설계 결정, 해결 과정처럼 포트폴리오로 보여 줄 글만 올린다.

- `_posts/YYYY-MM-DD-제목.md`로 만든다. Front Matter 양식은 `CLAUDE.md`에 있다.
- Front Matter의 `area:`로 영역이 정해진다. 영역 이름 · 설명 · 색은 `_data/blog_areas.yml`에서 고치고, 새 영역도 여기에 한 줄 추가한다.
- 영역 카드는 최근에 글을 쓴 영역부터 나온다. 카드나 글 옆 영역 태그를 누르면 그 영역 글만 보인다.
- 글 목록은 최신순, 한 페이지에 10개씩. 목록에 보이는 요약은 본문 첫 문단이다.
- 첫 글을 올리면 홈의 「최근 글」과 검색창의 「최근 글」이 자동으로 나타난다.

## 그 밖에 고칠 곳

- About의 **Skills** 목록: `_data/skills.yml` (직접 맡아 쓴 기술만)
- 홈의 소개 문장, 타이핑 문구, 터미널 내용: `index.html`
- 상단 메뉴와 검색창(최근 글 · 프로젝트 바로가기, 입력하면 실시간 결과): `_layouts/default.html`
- 포트폴리오 화면 스타일: `assets/css/portfolio.css`

## 로컬에서 미리 보기

```bash
bundle exec jekyll serve
# http://localhost:4000
```
