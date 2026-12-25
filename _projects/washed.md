---
title: Washed
type: team            # team(팀 프로젝트) 또는 personal(개인 프로젝트)
order: 1
start: 2026-09-11           # 시작일 (홈 「최근 프로젝트」 정렬 기준)
summary: 기숙사 공용 세탁기의 헛걸음과 순서 다툼을 원격 줄서기·자동 배정·QR 인증·알림으로 푼 웹 서비스
period: 2026.09.11 – 09.21
team: 2BA · 4명
role: 프로젝트 통합 · 백엔드(인증 · 알림)
logo: /assets/images/projects/logos/washed.png
thumbnail: /assets/images/projects/washed-cover.jpg
accent: "#2F63B8"
tint: "#EAF1FB"
stack: [Next.js 16, React 19, TypeScript, Tailwind CSS 4, PostgreSQL (Neon), Web Push, Vercel, Claude Code]
links:
  - label: 서비스 바로가기
    url: https://washed-eulji.vercel.app
    kind: live
  - label: GitHub 저장소
    url: https://github.com/JHee0209/Washed
    kind: code
files:
  - label: 최종 발표 자료
    url: /assets/files/washed-team-final.pdf
stack_flow:
  caption: 학생이 휴대폰으로 세탁기 · 건조기 줄을 서면, 서버가 배정 · 만료 · 남은 시간을 판정해 데이터베이스에 저장하고 차례가 오면 휴대폰으로 알림을 보낸다. 화면과 서버를 Next.js 하나로 만들어 Vercel에 함께 배포했다.
  nodes:
    - kind: 사용자
      en: User
      user: true
      name: 기숙사 학생 · 관리자
      sub: 모바일 · 4개 언어
    - kind: 화면
      en: Frontend
      icons: [nextdotjs, react]
      name: Next.js 16 · React 19
      sub: 줄서기 · 사용 타이머 · 관리자 콘솔
      host: Vercel 배포
      host_icon: vercel
    - kind: 서버
      en: Backend
      icons: [nextdotjs, typescript]
      name: Next.js Route Handler
      sub: 인증 · 기기 상태 · 배정 · 알림
      host: Vercel 배포
      host_icon: vercel
      mine: true
    - kind: 데이터베이스
      en: Database
      icons: [postgresql, neon]
      name: PostgreSQL (Neon)
      sub: Preview · Production 분리
  links: [HTTPS, "API 호출 (/api)", "Neon 드라이버"]
  support_label: 외부 서비스 · 협업
  support:
    - glyph: bell
      name: Web Push
      sub: 차례 · 만료 알림을 휴대폰으로
    - icon: resend
      name: Resend
      sub: 인증 · 안내 메일 발송
    - icon: github
      name: GitHub · Vercel Preview
      sub: PR마다 미리보기 배포
architecture:
  caption: Next.js 하나로 화면과 서버 API를 함께 만들었다. 배정 · 만료 · 권한 · 시간 정책은 브라우저가 아니라 서버가 판정한다.
  repo: https://github.com/JHee0209/Washed
  layers:
    - name: 사용자
      nodes:
        - label: 기숙사 학생
          note: 모바일 · 4개 언어
        - label: 관리자
          note: 데스크톱 관리 콘솔
      link: HTTPS
    - name: 화면
      host: Vercel · Next.js 16 · React 19
      nodes:
        - id: machine
          label: 사용자 화면
          note: 홈 · 줄서기 · 사용 타이머 · 알림
          mine: part
        - label: 관리자 콘솔
          note: 기기 · 사용자 · 문의 관리
      link: Route Handler(/api) 호출
    - name: 서버
      host: Next.js Route Handler · TypeScript
      cols: 3
      nodes:
        - id: auth
          label: 로그인 · 인증
          note: 세션 · 회원가입 · 비밀번호 재설정
          mine: part
        - id: machine
          label: 기기 상태 · 사용 종료
          note: 세탁기 · 건조기 상태
          mine: full
        - id: time
          label: 시간 안내
          note: 경고 시각 · 다음 배정 예상 시간
          mine: full
        - id: push
          label: Web Push 알림
          note: 구독 · 발송
          mine: full
        - label: 줄서기 · 자동 배정
          note: FIFO 대기열
        - label: QR 인증
          note: 정적 QR + HMAC 검증
        - label: 만료 스케줄러
          note: 배정 · 수거 만료 판정
        - label: 알림함
          note: 읽음 · 안 읽음
        - label: 이용 기록 · 문의 · 프로필
          note: 사용자 정보
      link: Neon 서버리스 드라이버 · 외부 서비스 호출
    - name: 데이터 · 외부
      cols: 3
      nodes:
        - label: PostgreSQL
          note: Neon (Preview · Production 분리)
        - id: push
          label: 브라우저 푸시 서비스
          note: web-push 라이브러리로 발송
          mine: full
        - id: email
          label: Resend
          note: 인증 · 안내 메일 발송
          mine: part
    - name: 협업
      cols: 2
      nodes:
        - id: integration
          label: GitHub · Vercel Preview
          note: dev 통합 · main 배포, PR마다 미리보기
          mine: part
        - label: Claude Code 규칙
          note: CLAUDE.md · Skill · 검증 순서
  mine:
    - id: auth
      title: 로그인 · 인증
      part: true
      did:
        - 사용자가 서비스에 들어오는 로그인 · 인증 흐름
    - id: machine
      title: 홈 기기 상태 · 사용 종료
      did:
        - 홈에서 세탁기 · 건조기 상태를 보여 주는 기능
        - 사용 종료 처리
    - id: time
      title: 시간 안내
      did:
        - 정책 시간에 맞춘 경고 시각 표시
        - 다음 배정 예상 시간 안내
      prs: [88]
    - id: push
      title: Web Push 알림
      did:
        - 브라우저 Push 알림 구독과 발송
    - id: email
      title: 메일 발송 검증
      part: true
      did:
        - 이메일 발송을 실제 운영 환경에서 검증
    - id: integration
      title: 프로젝트 통합
      part: true
      did:
        - README와 dev 통합 흐름 관리
        - "대표 PR (팀 역할 분담표 기준)"
      prs: [15, 16, 17, 23, 27, 70, 71, 73, 83, 90]
metrics:
  - value: "12 / 12"
    label: MVP 기능 완료
  - value: "50"
    label: 머지된 PR (팀 전체)
  - value: "4개"
    label: 지원 언어
highlights:
  - 실시간 기기 현황 → 줄서기 → FIFO 배정 → QR 인증 → 알림을 한 흐름으로 연결
  - 로그인·인증, 기기 상태, 사용 종료, Web Push 알림 담당
  - CLAUDE.md와 Skill로 AI 작업 규칙과 검증 절차를 고정
gallery:
  - src: /assets/images/projects/washed-design.jpg
    caption: Claude Design 시안(왼쪽)과 실제 구현 화면
  - src: /assets/images/projects/washed-desktop.jpg
    caption: 넓은 화면에서도 사용자 UI를 가운데에 맞춘 반응형 화면
  - src: /assets/images/projects/washed-admin.jpg
    caption: 관리자 기기 관리 화면 (개인정보는 가린 공개용 캡처)
---

## 어떤 서비스인가요

기숙사 세탁실은 내려가 봐야 빈 기기가 있는지 안다. 모두 사용 중이면 언제 다시 내려가야 할지 모르고, 기다리는 사람이 여럿이면 순서를 두고 다툼이 생긴다.

Washed는 이 과정을 하나의 상태 흐름으로 묶었다. 학생은 방에서 기기 현황을 보고 줄을 선다. 차례가 오면 서버가 빈 기기를 자동으로 배정하고 알림을 보낸다. 세탁실에서 배정받은 기기의 QR을 찍으면 사용이 시작되고, 끝나면 다음 사람에게 자동으로 넘어간다.

```text
기기 현황 → 원격 줄서기 → FIFO 자동 배정 → 알림 → QR 인증 → 사용 타이머 → 수거 → 이용 기록
```

## 내가 맡은 일

팀에서 **프로젝트 통합과 백엔드의 인증·알림 영역**을 맡았다.

- **로그인과 인증** — 사용자가 서비스에 들어오는 첫 흐름
- **홈 기기 상태와 사용 종료** — 세탁기·건조기 상태 조회, 사용 종료 처리
- **알림** — Web Push 알림과 이메일 운영 검증
- **경고 시각과 다음 배정 예상 시간** — 정책 시간을 화면에 정확히 보여 주기
- **통합 흐름 관리** — README와 dev 통합 흐름 정리

대표 PR: [#15](https://github.com/JHee0209/Washed/pull/15) · [#16](https://github.com/JHee0209/Washed/pull/16) · [#17](https://github.com/JHee0209/Washed/pull/17) · [#23](https://github.com/JHee0209/Washed/pull/23) · [#27](https://github.com/JHee0209/Washed/pull/27) · [#70](https://github.com/JHee0209/Washed/pull/70) · [#71](https://github.com/JHee0209/Washed/pull/71) · [#73](https://github.com/JHee0209/Washed/pull/73) · [#83](https://github.com/JHee0209/Washed/pull/83) · [#88](https://github.com/JHee0209/Washed/pull/88) · [#90](https://github.com/JHee0209/Washed/pull/90)

## 무엇을 바꿨나

처음 만든 화면은 `localStorage`와 가짜 데이터로 움직이는 프로토타입이었다. 실제 서비스로 옮기면서 생긴 문제를 하나씩 고쳤다.

| 문제 | 원인 | 바꾼 방법 |
|---|---|---|
| 여러 사람이 같은 상태를 볼 수 없다 | 데이터가 각자의 브라우저에만 있다 | 실제 세션 · API · PostgreSQL로 옮겼다 |
| 같은 기기가 두 사람에게 배정될 수 있다 | 배정 판단을 화면(클라이언트)에서 했다 | 서버와 DB가 배정을 판정하게 바꿨다 |
| 앱을 닫으면 만료 처리가 멈춘다 | 시간 정책이 브라우저 실행에 기대고 있었다 | 만료 판정을 서버 스케줄러 라우트로 분리했다 |
| 알림을 켰는데 오지 않는다 | 브라우저 권한과 실제 구독 상태를 같은 것으로 봤다 | `PushSubscription`과 권한 상태를 나눠서 관리했다 |

## 팀이 일한 방식

- **AI에게 규칙부터 줬다.** `CLAUDE.md`에 브랜치 규칙, 금지 사항, 검증 순서를 적고, 반복 작업은 Skill(`issue-inplementation`, `pre-pr-check`)로 만들었다. commit · push · PR · merge는 사람이 단계마다 승인했다.
- **"완료" 보고를 그대로 믿지 않았다.** PR 전에 `tsc` → `build` → `lint` → `test` → `git diff` 순서로 다시 확인하고, Vercel Preview로 실제 화면을 봤다.
- **dev에서 통합하고 main은 배포용으로 남겼다.** Issue 하나에 브랜치 하나, PR은 항상 `dev`로 보냈다.

## 다음에 다르게 할 것

- 프로토타입 단계부터 실제 데이터 모델과 API 경계를 먼저 정한다. 가짜 데이터를 걷어내는 비용이 컸다.
- E2E 테스트와 화면 캡처 자동화를 초기에 넣어 PR마다 UI 회귀를 확인한다.
- Preview · Production 환경 변수와 DB branch 매핑을 문서 한 곳에서 관리한다.
