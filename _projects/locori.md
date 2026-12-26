---
title: LOCORI
type: team            # team(팀 프로젝트) 또는 personal(개인 프로젝트)
order: 3
start: 2026-11-20           # 시작일 (홈 「최근 프로젝트」 정렬 기준)
summary: 한 골목의 가게들이 함께 쓰는 예약 CRM. 예약한 손님에게 골목의 다음 가게를 이어서 추천한다
period: 2026.11.20 – 12.09
team: 퇴근하겠어 · 5명
role: 백엔드 — 코스 추천 · 쿠폰 · 시드 데이터 · API 계약
logo: /assets/images/projects/logos/locori.png
thumbnail: /assets/images/projects/locori-cover.jpg
accent: "#9B5DE5"
blog_color: "#0E9F77"   # Tech Blog 목록에서 프로젝트 이름 · 썸네일 대체 배경에 쓰는 색
tint: "#F6F0FD"
stack: [Java 21, Spring Boot 4.1, JPA, MySQL 8.4 · TiDB, Flyway, JUnit · Testcontainers, React 19, Vite, SSE]
links:
  - label: 서비스 바로가기
    url: https://alley-crm.vercel.app
    kind: live
  - label: GitHub 저장소
    url: https://github.com/Leave-421/alley-crm
    kind: code
files:
  - label: 개인 발표 자료
    url: /assets/files/locori-personal.pdf
  - label: 행사 알림 개선 스터디
    url: /assets/files/locori-notification-study.pdf
  - label: 팀 발표 자료
    url: /assets/files/locori-team.pdf
stack_flow:
  caption: 손님 · 사장님 · 상인회가 쓰는 웹 화면이 서버에 요청을 보내면, 서버가 예약 · 쿠폰 · 알림을 처리해 데이터베이스에 저장한다. 새 알림은 서버가 화면으로 바로 보내 준다.
  nodes:
    - kind: 사용자
      en: User
      user: true
      name: 손님 · 사장님 · 상인회
      sub: 웹 브라우저로 접속
    - kind: 화면
      en: Frontend
      icons: [react, vite]
      name: React 19 · Vite
      sub: 역할별 화면 · 3D 골목 지도
      host: Vercel 배포
      host_icon: vercel
    - kind: 서버
      en: Backend
      icons: [springboot, openjdk]
      name: Spring Boot 4.1 · Java 21
      sub: 예약 · 코스 추천 · 쿠폰 · 알림 · 정산
      host: Render 배포
      host_icon: render
      mine: true
    - kind: 데이터베이스
      en: Database
      icons: [tidb, mysql]
      name: TiDB Cloud
      sub: MySQL과 호환되는 클라우드 DB
  links: [HTTPS, "REST API · 실시간 알림(SSE)", "Spring Data JPA"]
  support:
    - icon: githubactions
      name: GitHub Actions
      sub: PR마다 테스트 · 빌드 자동 검사
    - icon: flyway
      name: Flyway
      sub: DB 구조 변경 이력 관리
    - icon: mysql
      name: MySQL 8.4 · Testcontainers
      sub: 실제 DB로 테스트
architecture:
  caption: 데이터는 하나, 화면은 역할마다 다르다. 서버는 예약 · 쿠폰 · 잔액을 한 트랜잭션으로 묶기 위해 도메인별 모듈로 나눈 모놀리스다.
  repo: https://github.com/Leave-421/alley-crm
  layers:
    - name: 사용자
      nodes:
        - label: 손님
          note: 회원 · 비회원 예약
        - label: 사장님
          note: 예약 관리 · 방문 기록
        - label: 상인회
          note: 대시보드 · 공동 기금
      link: HTTPS
    - name: 화면
      host: Vercel
      nodes:
        - label: React 19 · Vite
          note: 역할별 화면 · 3D 골목 지도
      link: /api/* 요청을 서버로 전달 · 실시간 알림은 SSE
    - name: 서버
      host: Render · Spring Boot 4 · Java 21
      cols: 3
      nodes:
        - label: 예약
          note: 정원 · 변경 · 취소
        - id: recommend
          label: 코스 추천
          note: 방문 흐름 · 지역 인기
          mine: full
        - id: coupon
          label: 쿠폰
          note: 가게 · 상인회 쿠폰
          mine: full
        - id: notify
          label: 알림 · SSE
          note: 행사 알림 저장
          mine: part
        - label: 정산
          note: 소개 수수료 · 월 정산
        - label: 잔액 · 공동 기금
          note: 가상 잔액
        - label: 분석
          note: 방문 흐름 · 재방문 지표
        - label: 계정 · 가게 · 고객
          note: 로그인 · 권한
        - id: seed
          label: 시연 데이터
          note: 대표 메뉴 · 이미지
          mine: full
      link: Spring Data JPA · Flyway
    - name: 데이터
      cols: 2
      nodes:
        - label: TiDB Cloud
          note: 운영 DB (MySQL 호환)
        - label: MySQL 8.4
          note: 로컬 · CI 테스트 (Testcontainers)
    - name: 협업
      cols: 2
      nodes:
        - id: contract
          label: 기획 · API 계약 문서
          note: 요청 · 응답 · 에러 코드 기준
          mine: part
        - label: GitHub Actions CI
          note: 프론트 lint · build, 백엔드 test · bootJar
  mine:
    - id: recommend
      title: 코스 추천
      did:
        - 추천 세 칸 중 두 칸은 방문 흐름, 한 칸은 지역 인기로 먼저 배치
        - 방문 흐름 추천이 노출되는 가게 15곳 중 **1곳 → 12곳**
      prs: [360]
    - id: coupon
      title: 쿠폰
      did:
        - 선착순 쿠폰은 남은 수량이 있을 때만 발급하는 조건부 UPDATE로, 3장 한정 · 8명 동시 요청에서 **초과 발급 0건**
        - 가게 탈퇴 · 운영 중단과 겹치면 가게 행을 먼저 잠가 잘못된 발급과 복원을 막음
        - 예약이 취소돼도 지표에서 빠지지 않는 쿠폰 적용 이력
      prs: [254, 367, 541, 535]
    - id: notify
      title: 행사 알림 저장
      part: true
      did:
        - 회원 1만 명 알림 저장 SQL **20,001회 → 1회** (INSERT … SELECT)
        - 행사가 커밋된 뒤 별도 트랜잭션으로 저장, 알림 완료 p95 **7.8초 → 0.12초**
      prs: [470, 478]
    - id: seed
      title: 시연 데이터
      did:
        - 대표 메뉴 · 이미지 시드로 메뉴 API와 지도 화면을 같은 데이터로 검증
      prs: [533]
    - id: contract
      title: 기획 · API 계약
      part: true
      did:
        - 코스 제안 API 계약을 정하고, 팀원이 그 계약대로 추천 화면을 구현
        - 기획 PR 18건
metrics:
  - value: "20,001 → 1"
    label: 알림 1만 건 저장에 쓴 SQL 실행 수
  - value: "7.8초 → 0.12초"
    label: 행사 알림 완료 시간 (p95)
  - value: "1 → 12곳"
    label: 방문 흐름 추천이 노출되는 가게 (15곳 중)
highlights:
  - 회원 1만 명의 알림을 한 번에 저장하게 바꿔, 7.4초 걸리던 작업을 0.1초로 단축
  - 여러 명이 동시에 눌러도 선착순 쿠폰이 준비한 수량까지만 나가게 처리
  - 한쪽으로 쏠리던 추천을 종류별로 나눠, 방문 기록 기반 추천이 보이는 가게를 1곳에서 12곳으로 확대
gallery:
  - src: /assets/images/projects/locori-me-6.jpg
    caption: 행사 알림 저장 구조와 개선 결과
  - src: /assets/images/projects/locori-study-7.jpg
    caption: 설계를 하나씩 더하며 측정한 단계별 결과
  - src: /assets/images/projects/locori-me-3.jpg
    caption: 추천 3칸을 유형별로 우선 배치한 결과
  - src: /assets/images/projects/locori-assoc.jpg
    caption: 상인회 대시보드 (시연 데이터)
---

## 어떤 서비스인가요

골목에 놀러 가면 보통 한 가게에서 끝난다. 손님은 다음 가게를 또 따로 찾아야 하고, 사장님은 옆 가게 손님을 이어 받을 방법이 없다. 상인회는 공동마케팅이 실제 방문으로 이어졌는지 알 수 없다.

LOCORI는 한 골목의 가게들이 **함께 쓰는** 예약 서비스다. 식당을 예약한 손님에게 그 골목의 다음 가게를 추천하고, 실제 방문으로 이어진 소개만 성과로 센다. 소개 수수료는 상인회 공동 기금으로 모이고, 상인회는 이 기금으로 쿠폰을 발행해 다시 손님을 부른다.

| 손님 | 사장님 | 상인회 |
|---|---|---|
| 다음 가게를 추천받고 이어서 예약 | 예약을 받고 실제 방문을 기록 | 골목 전체 성과를 보고 쿠폰 발행 |

## 내가 맡은 일

5명 중 백엔드 개발자로 **코스 추천, 쿠폰, 시드 데이터, 기획과 API 계약**을 맡았다. 개발 PR 85건, 기획 PR 18건을 작성했다.

일을 나눌 때 기준을 하나 세웠다. **"사용자에게 응답하기 전에 반드시 끝나야 하는가?"** 쿠폰 발급, 예약 취소와 쿠폰 복원처럼 꼭 끝나야 하는 일은 요청 안에서 바로 확정했다. 행사 알림이나 다음 가게 추천처럼 나중에 해도 되는 일은 따로 처리했다. 그래서 추천이 실패해도 예약은 그대로 유지된다.

## 문제 해결 1 · 회원 1만 명 알림 저장, SQL 20,001번을 1번으로

### 문제

상인회가 쿠폰 행사를 열면 모든 손님 회원에게 알림을 저장한다. 기존 코드는 회원 한 명마다 `INSERT` 한 번, 방금 만든 ID 조회 한 번을 했다. 회원 1만 명이면 DB를 20,001번 부른다. 알림 저장에 평균 7.4초가 걸렸다. ([#462](https://github.com/Leave-421/alley-crm/issues/462))

### 방법 고르기

같은 조건(회원 1만 명, 방식별 20회)에서 저장 방식 네 가지를 비교했다.

| 방식 | API 평균 응답 |
|---|---|
| 한 명씩 INSERT (기존) | 14.2초 |
| JDBC Batch | 0.36초 |
| 다중 행 INSERT | 0.29초 |
| **INSERT … SELECT (채택)** | **0.13초** |

`INSERT … SELECT`는 DB가 회원 표를 직접 읽어 한 번에 넣는다. 만든 알림의 ID를 하나씩 돌려받기는 어렵지만, 행사 알림에서는 그 ID가 필요 없었다. ([#470](https://github.com/Leave-421/alley-crm/pull/470))

### 가장 빠른 방법의 숨은 함정

빠른 방법이 다른 기능을 막을 수 있었다. MySQL 기본 격리 수준(REPEATABLE READ)에서는 `INSERT … SELECT`가 읽는 회원 행에 공유 잠금이 걸린다. 알림을 저장하는 동안 회원이 정보를 수정하면 잠금 대기 시간 초과로 실패했다.

이 작업에만 **READ COMMITTED**를 적용했다. 회원을 읽을 때 잠금을 걸지 않아서, 같은 상황에서 회원 수정이 0.899ms 만에 성공했다. 서비스 전체 격리 수준은 바꾸지 않았다. 다른 트랜잭션의 동작까지 바뀌기 때문이다.

### 실패에 대비하기

- 행사가 커밋된 **뒤에만** 알림 작업을 만든다(`AFTER_COMMIT`). 행사가 롤백되면 알림도 생기지 않는다.
- 알림은 별도 트랜잭션(`REQUIRES_NEW`)에서 저장한다. 알림이 실패해도 행사는 그대로다.
- 잠금 대기 초과 같은 일시적 오류는 1초 → 2초 → 4초 간격으로 최대 3번 다시 시도한다. 모든 시도가 같은 중복 방지 키를 써서, 다시 시도해도 회원당 알림은 1건만 생긴다.

### 결과

| 측정 기준 | 개선 전 | 개선 후 |
|---|---|---|
| 알림 저장 평균 | 7,383.9ms | 98.2ms (98.67%↓) |
| 알림 저장 SQL 실행 | 20,001회 | 1회 |
| 알림 완료 시간 (p95) | 7.8초 | 0.12초 |

- 잠금 실패(오류 1205)를 테스트 환경에서 일부러 만들어, 첫 시도가 롤백되고 같은 키로 재시도해 성공하는 흐름을 확인했다. ([#478](https://github.com/Leave-421/alley-crm/pull/478))
- 알림 1만 건을 저장하는 도중 들어온 예약 60건이 모두 성공했다.
- 기존 테스트 913개가 모두 통과했다.

**남은 한계:** 서버가 강제로 종료되면 알림이 유실될 수 있다. 수치는 로컬 MySQL 기준이다. 다음에는 알림 작업을 DB에 먼저 기록해 두고 실패하면 다시 처리하는 구조로 바꾸고 싶다.

## 문제 해결 2 · 동시성 문제마다 다른 방법

모든 동시성 문제에 같은 잠금을 쓰지 않았다. 지켜야 하는 데이터에 맞춰 골랐다.

| 상황 | 막아야 하는 것 | 선택한 방법 | 결과 |
|---|---|---|---|
| 선착순 쿠폰 | 수량보다 많이 발급 | 남은 수량이 있을 때만 발급하는 조건부 `UPDATE` | 3장 한정 · 8명 동시 요청에서 초과 발급 0건 |
| 가게 탈퇴 × 쿠폰 발급 | 탈퇴한 가게의 쿠폰이 남음 | 가게 행을 먼저 잠그고 잠금 순서 통일 | 사용 가능한 잔여 쿠폰 0장 |
| 운영 중단 × 예약 취소 | 잘못된 쿠폰 복원 | 가게 행 우선 잠금으로 최신 상태 확인 | 동시 처리 테스트 2/2 통과 (MySQL · TiDB) |

관련 PR: [#254](https://github.com/Leave-421/alley-crm/pull/254) · [#367](https://github.com/Leave-421/alley-crm/pull/367) · [#541](https://github.com/Leave-421/alley-crm/pull/541)

## 문제 해결 3 · 추천이 한쪽으로 쏠리던 문제

다음 가게 추천은 세 칸이다. 방문 기록 기반 추천과 공공데이터 기반 지역 인기 추천을 섞어서 보여 준다. 그런데 서로 다른 기준의 점수를 한 줄로 세워 비교하다 보니, 방문 흐름 추천이 계속 밀려났다. 15곳 중 1곳에서만 첫 추천 묶음에 방문 흐름 추천이 들어갔다.

같은 데이터로 세 가지 방법을 비교했다.

| 방법 | 방문 흐름 추천이 노출된 가게 |
|---|---|
| 기존 (한 줄 순위) | 1곳 |
| 점수 보정 | 11곳 (반대쪽 유형으로 쏠림) |
| **유형별 우선 배치 (채택)** | **12곳** |

추천 세 칸 중 두 칸은 방문 흐름, 한 칸은 지역 인기로 먼저 배치했다. 분석([#332](https://github.com/Leave-421/alley-crm/issues/332)) → 팀 정책 결정 → 구현([#360](https://github.com/Leave-421/alley-crm/pull/360)) 순서로 진행했다. 이 결과는 노출 기회가 늘었다는 뜻이고, 예약 전환율이나 추천 정확도는 측정하지 않았다.

## 팀에 남긴 것

팀이 회의에서 정한 내용을 기획 문서와 API 계약으로 정리하고, 실제 구현까지 이었다.

- **쿠폰 적용 이력** ([#535](https://github.com/Leave-421/alley-crm/pull/535)) — 예약이 취소돼 쿠폰이 복원돼도 과거 적용 기록이 지표에서 빠지지 않게 했다. 팀원이 쿠폰 지표 집계에 썼다.
- **대표 메뉴 · 이미지 시드 데이터** ([#533](https://github.com/Leave-421/alley-crm/pull/533)) — 같은 데이터로 메뉴 API와 지도 화면을 함께 검증했다.
- **코스 제안 API 계약** — 계약에 정한 요청 · 응답대로 팀원이 추천 화면을 구현했다.

팀 전체로는 3주 동안 PR 346개가 머지됐고, 백엔드 테스트는 1,067개였다. main 보호 규칙, 승인 1명 + CI 통과 후 squash merge, Testcontainers로 매번 새 MySQL에서 테스트하는 방식으로 협업했다.
