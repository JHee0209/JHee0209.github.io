---
title: IssuRO
type: personal            # team(팀 프로젝트) 또는 personal(개인 프로젝트)
order: 4
start: 2026-12-14           # 시작일 (홈 「최근 프로젝트」 정렬 기준)
summary: 팀의 GitHub 이슈를 담당자별 지하철 노선도로 보여 주는 웹 서비스. 누가 무엇을 맡았고, 어떤 이슈가 막혀 있고, 무엇부터 풀면 되는지 한눈에 본다
period: 2026.12.14 – 2026.12.25
role: 기획 · 디자인 · 개발 (1인)
logo: /assets/images/projects/logos/issuro.svg
thumbnail: /assets/images/projects/issuro-cover.jpg
accent: "#5835ED"
blog_color: "#6935ED"   # Tech Blog 목록에서 프로젝트 이름 · 썸네일 대체 배경에 쓰는 색
tint: "#F0EDFE"
stack: [JavaScript, HTML, CSS, Node.js, Vercel Functions, GitHub App, GitHub REST API, iron-session, Playwright]
links:
  - label: 서비스 바로가기
    url: https://issuro.vercel.app
    kind: live
  - label: 예시 노선도
    url: /projects/issuro/demo/
    kind: live
  - label: GitHub 저장소
    url: https://github.com/JHee0209/IssuRO
    kind: code
stack_flow:
  caption: GitHub로 로그인해 저장소를 고르면, 서버가 내 계정으로 이슈 · PR · 브랜치를 읽기 전용으로 불러오고 화면이 담당자별 노선도로 그린다. 로그인하지 않아도 ?repo= 링크로 공개 저장소를 볼 수 있다.
  nodes:
    - kind: 사용자
      en: User
      user: true
      name: 팀원
      sub: GitHub 로그인 · ?repo= 링크 공유
    - kind: 화면
      en: Frontend
      icons: [html5, css, javascript]
      name: HTML · CSS · JavaScript
      sub: 빌드 없는 정적 웹 · 노선도 그리기
      host: Vercel 배포
      host_icon: vercel
    - kind: 서버
      en: Backend
      icons: [nodedotjs, vercel]
      name: Vercel Functions · Node.js
      sub: GitHub 로그인 · 조회 대행 · 토큰 갱신
      host: Vercel 배포
      host_icon: vercel
    - kind: 외부 API
      en: External
      icons: [github]
      name: GitHub App · REST API
      sub: 로그인 · 이슈 · PR · 브랜치 조회
  links: [HTTPS, "/api (로그인 시)", "로그인 · REST API"]
  support_label: 보안 · 테스트
  support:
    - glyph: lock
      name: 암호화 쿠키 세션
      sub: 토큰은 서버만 읽음 (iron-session)
    - glyph: test
      name: 모의 GitHub 서버
      sub: 단위 · API · 브라우저 테스트
architecture:
  caption: 화면은 빌드 없는 정적 파일이고, GitHub 로그인과 조회 대행만 Vercel Functions가 맡는다. 로그인하지 않으면 브라우저가 GitHub를 직접 부른다.
  repo: https://github.com/JHee0209/IssuRO
  solo: true
  layers:
    - name: 사용자
      cols: 2
      nodes:
        - label: GitHub 로그인
          note: 승차권 발급 · 내 저장소 · 조직 저장소 고르기 · 내 노선 강조
        - label: 로그인 없이
          note: ?repo= 링크로 공개 저장소 보기
      link: 브라우저
    - name: 화면
      host: Vercel · HTML · CSS · JavaScript
      cols: 3
      nodes:
        - id: ui
          label: home.js · main.js
          note: 첫 화면 승차권 · 저장소 고르기 · 마감일
        - id: ui
          label: render.js · layout.js
          note: 노선도 · 요약 카드 · 탭 · 가는 길
        - id: deps
          label: deps.js
          note: 선행 관계 읽기 · 상태 판단
        - id: proxy
          label: github.js
          note: 조회 · ETag 재사용 · 한도 처리
        - id: auth
          label: auth.js
          note: 로그인 · 프로필 메뉴 · 남은 조회 수
        - id: ui
          label: common.js
          note: 저장소 · 인증 방식 · 공통 상태
      link: /api (로그인 시) · 로그인 안 하면 api.github.com 직접
    - name: 서버
      host: Vercel Functions · Node.js
      cols: 3
      nodes:
        - id: auth
          label: api/auth
          note: 로그인 · 저장소 연결 · 로그아웃 (state · PKCE)
        - id: proxy
          label: api/github
          note: 이슈 · 브랜치 · 저장소 · 조직 조회 대행
        - id: auth
          label: server/session
          note: 암호화 쿠키 · 토큰 자동 갱신
      link: 로그인 · REST API (If-None-Match)
    - name: 외부
      cols: 2
      nodes:
        - id: proxy
          label: GitHub
          note: GitHub App · REST API
        - id: proxy
          label: 브라우저 저장소
          note: 불러온 결과 · 마감일 기억
  mine:
    - id: deps
      title: 선행 관계와 상태 판단
      did:
        - 이슈 본문의 「선행」 · Depends on · Blocked by 표기를 읽어 대기 관계 계산
        - 브랜치 · PR · 라벨 흔적으로 이슈 상태 **6가지** 자동 판단, 서로 기다리는 이슈(순환) 찾기
    - id: auth
      title: GitHub 로그인
      did:
        - GitHub App 로그인에 state · PKCE(S256) 확인, 권한은 이슈 · PR · 코드 **읽기만** 받고 사용자가 고른 저장소에만 적용
        - 로그인 버튼 하나로 GitHub에서 조직 · 저장소 고르기까지 이어지는 흐름
        - 토큰은 iron-session 암호화 쿠키(HttpOnly · Secure · SameSite=Strict)에만 두고 만료 전 자동 갱신
    - id: proxy
      title: 조회 대행과 한도 관리
      did:
        - 로그인 사용자는 서버가 내 계정으로 대신 조회해, 같은 와이파이의 공용 한도(IP당 시간당 60번)를 피함
        - 정해진 조회만 허용하고 입력값 · 요청 출처를 검사, ETag로 바뀐 게 없으면 한도를 쓰지 않음
    - id: ui
      title: 노선도 화면
      did:
        - 승차권 모양 첫 화면, 담당자 한 명이 노선 하나 · 이슈 하나가 역 하나인 노선도와 가장 큰 병목 표시
        - 요약 카드 3개(가장 많이 기다리는 이슈 · 누가 먼저 끝내야 하나 · 이슈 정리)와 탭 3개
    - id: test
      title: 테스트
      did:
        - 모의 GitHub 서버로 단위 · API 테스트와 Playwright 브라우저 테스트 작성, PR마다 GitHub Actions로 자동 실행
metrics:
  - value: "6가지"
    label: 이슈 상태를 자동으로 판단
  - value: "3가지"
    label: 브랜치 · PR · 라벨로 진행 중을 자동 표시
  - value: "읽기 전용"
    label: 사용자가 고른 저장소만, 쓰기 권한 없이
highlights:
  - 담당자 한 명이 노선 하나, 이슈 하나가 역 하나인 노선도로 팀의 이슈를 보여 줌
  - 이슈 본문의 선행 이슈를 읽어 누가 누구를 기다리는지, 무엇부터 풀면 되는지 계산
  - GitHub App 로그인으로 조회 한도 문제를 풀고, 사용자가 고른 저장소만 비공개까지 읽기 전용으로 조회
gallery:
  - src: /assets/images/projects/issuro-dash.jpg
    caption: 담당자별 노선도 (예시 데이터)
  - src: /assets/images/projects/issuro-brief.jpg
    caption: 지금 확인할 것 — 요약 카드 3개와 담당자 노선 순서
  - src: /assets/images/projects/issuro-start.jpg
    caption: 승차권 모양의 첫 화면 — GitHub로 로그인하고 저장소를 고른다
---

## 어떤 서비스인가요

팀 프로젝트를 하다 보면 이슈가 금방 수십, 수백 개로 늘어난다. 목록만 봐서는 누가 무엇을 맡았는지, 어떤 이슈가 다른 이슈를 기다리느라 멈춰 있는지 알기 어렵다.

IssuRO(이슈로)는 GitHub 저장소를 고르면 이슈를 **지하철 노선도**로 바꿔 보여 준다. 담당자 한 명이 노선 하나, 이슈 하나가 역 하나다. 역 모양으로 상태를 구분해서, 노선만 훑어봐도 누가 얼마나 끝냈고 무엇이 남았는지 보인다.

```text
저장소 고르기 → 이슈 · PR · 브랜치 불러오기 → 선행 관계 읽기 → 담당자별 노선도
```

이름은 Issue + Route + 路(길 로)에서 왔다. 처음에는 「이슈 노선도」라는 정적 웹 도구로 시작해, GitHub 로그인과 서버 함수를 더하면서 IssuRO가 됐다.

## 볼 수 있는 것

- **첫 화면** — 아직 발급 전인 승차권 모양 카드에 GitHub 로그인 버튼 하나. 처음 로그인하면 GitHub에서 조직과 저장소를 고르고, 돌아오면 그 저장소를 바로 열거나 계정 · 조직별 목록에서 골라 연다
- **팀 현황** — 전체 이슈 수, 완료한 수, 남은 수와 진행률. 위쪽에 「업데이트」 버튼과 마지막으로 불러온 시각, GitHub 저장소 바로가기
- **담당자별 노선도** — 완료 → 진행 중 → 바로 시작 → 기다리는 중 순서로 역이 놓이고, 다른 이슈가 가장 많이 기다리는 이슈(가장 큰 병목)는 이중 원으로 표시. 역에 마우스를 올리면 상태 · 진행 중으로 본 근거 · 기다리는 이슈를 말풍선으로 보여 준다. 로그인한 본인의 노선은 연한 보라색으로 강조하고, 담당자 프로필에 마우스를 올리면 그 사람의 노선만 또렷하게 보여 준다
- **지금 확인할 것** — 가장 많이 기다리는 이슈 · 누가 먼저 끝내야 하나 · 이슈 정리, 요약 카드 3개
- **담당자 노선 순서** — 남은 이슈마다 먼저 끝나야 하는 이슈와 다음에 할 일
- **이슈 전체 보기** — 고른 이슈를 시작하기 전에 끝나야 하는 이슈를 단계별로
- **이슈 정리** — 선행 번호를 못 찾은 이슈, 서로 기다리는 이슈, 담당자 없는 이슈, 선행보다 먼저 시작한 이슈를 모아 GitHub에서 바로 고치게 안내

주소가 `?repo=owner/repo` 형태로 바뀌어서 그 링크를 보내면 팀원도 같은 노선도를 본다(공개 저장소는 로그인 없이). 마감일을 넣으면 D-day가 함께 보이고, 저장소마다 브라우저에 기억해 둔다.

## 어떻게 동작하나

### 선행 관계는 이슈 본문에서 읽는다

따로 설정 화면을 만들지 않고, 사람들이 이미 쓰는 이슈 본문을 그대로 읽게 했다.

```text
### 선행
- #12

Depends on #12
Blocked by #12, #15
선행: #12
```

### 진행 상태는 흔적을 보고 판단한다

라벨을 일일이 붙이지 않아도 되게 했다. 이슈 번호가 들어간 브랜치(`feat/12-login`), `Closes #12`가 적힌 열린 PR, 진행 중 라벨 중 하나가 있으면 진행 중으로 본다.

| 상태 | 판단 기준 |
|---|---|
| 바로 시작 | 선행 이슈가 없거나 모두 닫힘 |
| 진행 중 | 이슈 번호가 들어간 브랜치나 열린 PR, 또는 진행 중 라벨 |
| 목으로 시작 가능 | 선행이 남았지만 `mock ready` · `계약 확정` 라벨이 있음 |
| 기다리는 중 | 열린 선행 이슈가 남아 있음 |
| 선행 확인 필요 | 적힌 선행 번호가 이슈 목록에 없음 (잘못 적은 번호, PR 번호 등) |
| 완료 | 이슈가 닫힘 |

### 조회 한도 문제를 GitHub 로그인으로 풀었다

GitHub는 로그인하지 않은 조회를 **공인 IP마다 시간당 60번**으로 제한한다. 같은 와이파이를 쓰는 사람들은 이 한도를 함께 쓰기 때문에, 여러 팀이 한 공간에서 쓰면 금방 바닥날 수 있다.

그래서 GitHub 로그인을 더했다. 로그인하면 서버(Vercel Functions)가 그 사람의 계정으로 대신 조회해서, 각자 자기 한도(시간당 5,000번)를 쓴다. 로그인하지 않아도 `?repo=` 링크로 공개 저장소를 볼 수 있다. 한 번 로그인하면 약 6개월 동안 유지된다.

| | 로그인 안 함 | GitHub 로그인 |
|---|---|---|
| 조회 한도 | 공인 IP마다 시간당 60번 | 내 계정 한도 (시간당 5,000번) |
| 조회 경로 | 브라우저 → GitHub | 브라우저 → 서버 → GitHub |
| 볼 수 있는 저장소 | 공개 저장소 (`?repo=` 링크) | 공개 저장소 + 연결한 계정 · 조직에서 고른 비공개 저장소 |
| 토큰 위치 | 없음 | 서버의 암호화 쿠키 |

### 사용자가 고른 저장소만 읽는다

처음에는 OAuth App으로 만들었다. 그런데 OAuth App으로 비공개 저장소를 읽으려면 쓰기까지 포함된 `repo` 권한이 필요하고, 조직이 앱 접근을 제한해 두면 저장소 목록에 조직이 나오지 않았다.

그래서 **GitHub App**으로 바꿨다. 사용자가 GitHub 화면에서 조직과 저장소를 직접 고르고, IssuRO는 그 저장소의 이슈 · PR · 코드 정보를 **읽기만** 한다. 비공개 저장소도 볼 수 있지만 아무것도 바꿀 수 없다. 조직마다 처음 한 번만 연결하면 같은 조직 팀원은 로그인만 하면 되고, 각자 GitHub에서 볼 수 있는 저장소만 보인다.

- 로그인할 때 `state`와 PKCE(S256)를 확인하고, 돌아갈 주소는 이 사이트 안으로만 허용한다.
- Access · Refresh Token은 iron-session으로 암호화한 `HttpOnly` · `Secure` · `SameSite=Strict` 쿠키에만 담는다. 브라우저 JavaScript는 토큰을 읽을 수 없다.
- 토큰이 만료되기 전에 서버가 Refresh Token으로 갱신한다. 같은 브라우저의 요청이 동시에 갱신을 시도하지 않도록 순서를 맞췄다.
- 서버가 대신 부르는 GitHub 주소는 이슈 · 브랜치 · 저장소 · 조직 · 연결한 곳 목록처럼 정해 둔 조회만 허용하고, owner · repo · 조직 이름 · page 값과 요청 출처를 검사한다.

### 한도를 아끼는 장치

- 같은 저장소를 30초 안에 다시 불러오지 않는다.
- 바뀐 게 없으면 `If-None-Match`(ETag)로 물어봐서, 로그인 상태의 304 응답은 한도를 쓰지 않는다.
- 노선도를 열면 저장해 둔 결과를 먼저 보여 주고, 마지막으로 불러온 지 30분이 지났을 때만 자동으로 다시 불러온다.
- 프로필 메뉴에 남은 조회 횟수와 초기화 시각(한국 시간)을 보여 주고, 얼마 남지 않았을 때만 노선도 아래에도 알린다.

### 배포에서 막힌 것

Vercel 무료(Hobby) 플랜은 서버 함수를 12개까지만 배포할 수 있다. GitHub 조회가 이슈 · 브랜치 · 저장소 · 조직 · 연결한 곳 목록 등 8가지로 늘어나면서 함수 수가 한도를 넘어 배포가 실패했다. 주소(`/api/github/<이름>`)는 그대로 두고, 조회 함수 8개를 `api/github/[kind].js` 하나로 합쳐 해결했다.

### 테스트

모의 GitHub 서버를 만들어 실제 GitHub를 부르지 않고 시험한다. 선행 관계 · 상태 판단 단위 테스트, 로그인 · 토큰 갱신 · 조회 대행 API 테스트, Playwright 브라우저 테스트를 두었다. PR을 올리면 GitHub Actions가 모두 자동으로 돌린다.

## 이슈를 쓰는 규칙까지 함께

노선도가 제대로 그려지려면 이슈가 규칙대로 쓰여 있어야 한다. 그래서 도구 안에 「이슈 만드는 법」을 넣었다.

- **직접 쓸 때 지킬 세 가지** — 담당자 지정, 본문에 선행 이슈 번호 적기, 끝나면 이슈 닫기
- **이슈 템플릿** — 저장소의 `.github/ISSUE_TEMPLATE/`에 넣으면 새 이슈 양식이 자동으로 채워진다
- **AI용 프롬프트** — 기획을 확정한 AI 대화에 붙여 넣으면 담당자 · 선행 · 브랜치 · PR 규칙에 맞춰 이슈 목록을 먼저 보여 주고, 확인을 받은 뒤 이슈를 만들도록 안내한다
