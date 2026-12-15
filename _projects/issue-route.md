---
title: 이슈 노선도
type: personal            # team(팀 프로젝트) 또는 personal(개인 프로젝트)
order: 4
start: 2026-12-14           # 시작일 (홈 「최근 프로젝트」 정렬 기준)
summary: 팀 프로젝트의 GitHub 이슈를 지하철 노선도처럼 보여 주는 웹 도구. 누가 무엇을 맡았고, 어떤 이슈가 막혀 있는지 한눈에 본다
period: 2026.12.14
role: 기획 · 디자인 · 개발 (1인)
thumbnail: /assets/images/projects/issue-route-cover.jpg
accent: "#0052A4"
tint: "#E9F1FA"
stack: [JavaScript, HTML, CSS, GitHub REST API, Netlify]
links:
  - label: 서비스 바로가기
    url: https://github-issue-route.netlify.app/
    kind: live
  - label: 예시 노선도
    url: https://github-issue-route.netlify.app/?repo=Leave-421/alley-crm
    kind: live
  - label: GitHub 저장소
    url: https://github.com/JHee0209/github_issue_route
    kind: code
stack_flow:
  caption: 팀원이 저장소 주소를 넣으면, 브라우저가 GitHub에서 이슈 · PR · 브랜치를 바로 불러와 담당자별 노선도로 그린다. 따로 만든 서버나 데이터베이스가 없다.
  nodes:
    - kind: 사용자
      en: User
      user: true
      name: 팀원
      sub: 저장소 주소 입력 · 링크 공유
    - kind: 화면
      en: Frontend
      icons: [html5, css, javascript]
      name: HTML · CSS · JavaScript
      sub: 빌드 없는 정적 웹 · 노선도 그리기
      host: Netlify 배포
      host_icon: netlify
    - kind: 외부 API
      en: External
      icons: [github]
      name: GitHub REST API
      sub: 이슈 · PR · 브랜치 조회
  links: ["?repo= 링크", "fetch 요청"]
  support_label: 보관 · 배포
  support:
    - glyph: lock
      name: 브라우저 저장소
      sub: 토큰은 사용자 브라우저에만 보관
    - icon: netlify
      name: Netlify
      sub: 빌드 없이 정적 파일 배포
architecture:
  caption: 빌드 없는 정적 웹 도구다. 브라우저가 GitHub REST API를 직접 불러 노선도를 그린다.
  repo: https://github.com/JHee0209/github_issue_route
  solo: true
  layers:
    - name: 사용자
      nodes:
        - label: 팀원
          note: 저장소 주소 입력 · ?repo= 링크 공유
      link: 브라우저
    - name: 화면
      host: Netlify · HTML · CSS · JavaScript
      cols: 3
      nodes:
        - id: ui
          label: main.js
          note: 시작 화면 · 버튼 · 처음 실행
        - id: ui
          label: render.js
          note: 노선 · 자세히 보기 · 가는 길 · 표
        - id: deps
          label: deps.js
          note: 선행 관계 읽기 · 상태 판단
        - id: github
          label: github.js
          note: 이슈 · PR · 브랜치 불러오기
        - id: github
          label: common.js
          note: 저장소 · 토큰 · 공통 상태
        - id: ui
          label: index.html · style.css
          note: 화면 뼈대 · 디자인
      link: fetch · 토큰은 api.github.com에만 전송
    - name: 외부
      cols: 2
      nodes:
        - id: github
          label: GitHub REST API
          note: 시간당 60번, 토큰을 넣으면 5,000번
        - id: github
          label: 브라우저 저장소
          note: 토큰은 사용자 브라우저에만 보관
  mine:
    - id: deps
      title: 선행 관계와 상태 판단
      did:
        - 이슈 본문의 「선행」 · Depends on · Blocked by 표기를 읽어 대기 관계 계산
        - 브랜치 · PR 흔적과 라벨로 이슈 상태 **6가지** 자동 판단
    - id: github
      title: GitHub 조회와 토큰
      did:
        - 이슈 · PR · 브랜치를 불러와 담당자별로 정리
        - 토큰 없이 공개 저장소 조회, 토큰은 브라우저에만 보관
    - id: ui
      title: 노선도 화면
      did:
        - 담당자 한 명이 노선 하나, 이슈 하나가 역 하나인 노선도
        - 먼저 풀 이슈, 이 이슈까지 가는 길, 누가 누구를 기다리는지 표
metrics:
  - value: "6가지"
    label: 이슈 상태를 자동으로 판단
  - value: "3가지"
    label: 브랜치 · PR · 라벨로 진행 중을 자동 표시
  - value: "서버 0대"
    label: 서버 · 데이터베이스 없이 브라우저만으로 동작
highlights:
  - 담당자 한 명이 노선 하나, 이슈 하나가 역 하나인 노선도로 이슈를 보여 줌
  - 이슈 본문의 선행 이슈를 읽어 누가 누구를 기다리는지, 먼저 풀 이슈를 계산
  - 브랜치 · PR 흔적만으로 진행 상태를 자동 반영
gallery:
  - src: /assets/images/projects/issue-route-dash.jpg
    caption: LOCORI 저장소(이슈 256개)를 불러온 노선도
  - src: /assets/images/projects/issue-route-start.jpg
    caption: 저장소 주소만 넣으면 시작하는 첫 화면
---

## 어떤 서비스인가요

팀 프로젝트를 하다 보면 이슈가 금방 수십, 수백 개로 늘어난다. 목록만 봐서는 누가 무엇을 맡았는지, 어떤 이슈가 다른 이슈를 기다리느라 멈춰 있는지 알기 어렵다.

이슈 노선도는 GitHub 저장소 주소만 넣으면 이슈를 **지하철 노선도**로 바꿔 보여 준다. 담당자 한 명이 노선 하나, 이슈 하나가 역 하나다. 역 모양으로 상태를 구분해서, 노선만 훑어봐도 누가 얼마나 끝냈고 무엇이 남았는지 보인다.

```text
저장소 입력 → GitHub에서 이슈 · PR · 브랜치 불러오기 → 선행 관계 읽기 → 담당자별 노선도
```

## 볼 수 있는 것

- **팀 현황** — 전체 이슈 수, 완료한 수, 남은 수와 진행률
- **노선** — 담당자별로 남은 이슈와 끝낸 이슈를 역으로 보여 주고, 사람마다 몇 개 중 몇 개를 끝냈는지 표시
- **노선 자세히 보기** — 담당자를 누르면 남은 이슈마다 선행 이슈, 기다리는 이슈, 끝내면 바로 시작할 수 있는 이슈를 보여 준다
- **먼저 풀어야 할 이슈** — 뒤에서 기다리는 이슈가 많은 순서
- **이 이슈까지 가는 길** — 고른 이슈를 시작하기 전에 끝나야 하는 이슈를 단계별로
- **누가 누구를 기다리나** — 담당자 사이의 대기 관계를 표로

링크가 `?repo=owner/repo` 형태로 바뀌어서, 그 주소를 팀원에게 보내면 같은 노선도를 바로 볼 수 있다. 마감일을 넣으면 D-day도 함께 보인다.

## 어떻게 동작하나

### 선행 관계는 이슈 본문에서 읽는다

따로 설정 화면을 만들지 않고, 사람들이 이미 쓰는 이슈 본문을 그대로 읽게 했다. 본문에 아래처럼 적혀 있으면 선행 관계로 인식한다.

```text
### 선행
- #12

Depends on #12
Blocked by #12, #15
선행: #12
```

### 진행 상태는 흔적을 보고 판단한다

라벨을 일일이 붙이지 않아도 되게 했다. 이슈 번호가 들어간 브랜치(`feat/12-login`)나 `Closes #12`가 적힌 열린 PR이 있으면 진행 중으로 본다.

| 상태 | 판단 기준 |
|---|---|
| 바로 시작 | 선행 이슈가 없거나 모두 닫힘 |
| 진행 중 | 이슈 번호가 들어간 브랜치나 열린 PR, 또는 진행 중 라벨 |
| 목으로 시작 가능 | 선행이 남았지만 `mock ready` · `계약 확정` 라벨이 있음 |
| 기다리는 중 | 열린 선행 이슈가 남아 있음 |
| 선행 확인 필요 | 적힌 선행 번호가 이슈 목록에 없음 (잘못 적은 번호, PR 번호 등) |
| 완료 | 이슈가 닫힘 |

### 빌드 없이 정적 파일만으로

설치할 패키지도 빌드 단계도 없다. 화면 뼈대(`index.html`), 디자인(`style.css`), 그리고 역할별로 나눈 스크립트 다섯 개가 전부다.

| 파일 | 하는 일 |
|---|---|
| `common.js` | 공통 도구, 저장소 · 토큰, 화면이 함께 쓰는 상태 |
| `deps.js` | 선행 관계 읽기, 담당자 정리, 이슈 상태 판단 |
| `github.js` | GitHub에서 이슈 · PR · 브랜치 불러오기 |
| `render.js` | 노선, 자세히 보기, 가는 길, 표 그리기 |
| `main.js` | 시작 화면, 버튼, 처음 실행 |

저장소를 그대로 Netlify에 올려 배포했다.

### 조회 제한과 토큰

공개 저장소는 토큰 없이 GitHub API를 시간당 60번 조회할 수 있다. Issues 읽기 권한만 있는 토큰을 넣으면 비공개 저장소도 보이고 시간당 5,000번까지 늘어난다. 토큰은 사용자 브라우저에만 보관하고 `api.github.com`에만 보낸다.

## 이슈를 쓰는 규칙까지 함께

노선도가 제대로 그려지려면 이슈가 규칙대로 쓰여 있어야 한다. 그래서 도구 안에 「이슈 만드는 법」을 넣었다.

- **직접 쓸 때 지킬 세 가지** — 담당자 지정, 본문에 선행 이슈 번호 적기, 끝나면 이슈 닫기
- **이슈 템플릿** — 저장소의 `.github/ISSUE_TEMPLATE/`에 넣으면 새 이슈 양식이 자동으로 채워진다
- **AI용 프롬프트** — 기획을 확정한 AI 대화에 붙여 넣으면 담당자 · 선행 · 브랜치 · PR 규칙에 맞춰 이슈 목록을 먼저 보여 주고, 확인을 받은 뒤 이슈를 만들도록 안내한다
