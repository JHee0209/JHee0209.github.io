---
layout: post
title: "회원 1만 명 알림 저장, SQL 20,001번을 1번으로"
description: 가장 빠른 저장 방법을 고르고 나서 마주친 공유 잠금, 그리고 실패해도 회원당 한 건을 지키는 방법
date: 2026-12-26 00:30:00 +0900
project: LOCORI
topic: MySQL
tags: [MySQL, Spring, 트랜잭션, 성능 개선]
thumbnail: /assets/images/blog/locori-bulk-notification.png
thumbnail_width: 1804
thumbnail_height: 872
thumbnail_alt: 데이터베이스로 모이는 알림 편지와 종 일러스트
key: "SQL 20,001 → 1"
key_label: 행사 알림 저장
summary:
  - label: 문제
    text: 상인회 쿠폰 행사 하나에 손님 1만 명 알림을 저장하면서 SQL을 20,001번 실행했고 평균 7.4초가 걸렸다.
  - label: 해결
    text: 저장 방식 네 가지를 같은 조건에서 재서 INSERT … SELECT 한 문장으로 바꾸고, 이 작업만 READ COMMITTED로 실행해 회원 행 잠금을 피했다.
  - label: 결과
    text: 알림 저장 평균 7,383.9ms → 98.2ms(98.67% 감소), DB CPU 약 91.6% 감소. 실패 후 재시도해도 회원당 정확히 1건.
role: "이 작업(E27, [#462](https://github.com/Leave-421/alley-crm/issues/462))의 주담당 — 저장 방식 비교 · 일괄 저장 구현([#470](https://github.com/Leave-421/alley-crm/pull/470)) · 재시도 통합 검증([#478](https://github.com/Leave-421/alley-crm/pull/478)). 공용 실행기([#466](https://github.com/Leave-421/alley-crm/pull/466))와 재시도 · 중복 방지([#471](https://github.com/Leave-421/alley-crm/pull/471))는 팀원의 작업 위에 연동했다."
---


LOCORI에서 상인회가 쿠폰 행사를 열면 손님 회원 모두에게 알림을 저장한다. 회원 1만 명 기준으로 이 저장에 7.4초가 걸렸고 SQL을 20,001번 실행했다. 저장 방식 네 가지를 같은 조건에서 재서 `INSERT … SELECT` 한 번으로 바꾼 과정, 그리고 가장 빠른 방법이 만든 잠금 문제와 실패 대비까지 정리한다.


## 문제: 행사 하나에 SQL 20,001번

기존 코드는 행사가 커밋된 뒤 손님 계정 ID를 모두 조회하고, 회원 한 명마다 `INSERT` 한 번과 방금 만든 ID를 읽는 `SELECT LAST_INSERT_ID()` 한 번을 반복했다.

```text
행사 커밋 → 손님 계정 1만 개 조회 → (INSERT + LAST_INSERT_ID) × 10,000 → SQL 20,001번
```

같은 조건에서 20번 재 보니 이랬다.

| 측정 (회원 1만 명, 20회) | 값 |
|---|---:|
| 알림 저장 평균 | 7,383.9ms |
| 행사 커밋 → 알림 완료 p95 | 7,806.8ms |
| 알림 저장에 쓴 SQL | 20,001회 |
| 20회 동안 DB CPU 사용 | 51.6 CPU-s |

### 지켜야 할 기준

이슈 #462에서 정한 완료 조건이다.

- 대상 회원마다 알림이 정확히 1건 — 누락 0건, 중복 0건
- 행사가 롤백되면 알림 0건, 알림 저장이 실패해도 행사와 공동기금은 그대로
- 쿠폰 선착순 발급 · 기금 반환 · 예약 같은 기존 기능은 그대로

시간 목표를 숫자로 정해 두지는 않았다. 대신 가능한 방법을 모두 같은 조건에서 재고 고르기로 했다.

## 해결 과정

### 1. 저장 방식 네 가지를 같은 조건에서 재기

격리된 MySQL에 회원 1만 명을 넣고, 같은 측정 세션에서 저장 방식 네 가지의 API 응답 시간을 비교했다. (이 실험은 알림을 요청 안에서 바로 저장하는 동기 방식으로 쟀다.)

<figure class="bars">
  <figcaption>API 평균 응답 시간 · 회원 1만 명</figcaption>
  <div class="bar"><span class="bar-name">한 명씩 INSERT (기존)</span><span class="bar-track"><i style="width:100%;background:#cbd5e1"></i></span><b>14,157.6ms</b></div>
  <div class="bar"><span class="bar-name">JDBC Batch</span><span class="bar-track"><i style="width:2.5%;background:#a5b4fc"></i></span><b>약 360ms</b></div>
  <div class="bar"><span class="bar-name">다중 행 INSERT</span><span class="bar-track"><i style="width:2%;background:#a5b4fc"></i></span><b>약 290ms</b></div>
  <div class="bar is-pick"><span class="bar-name">INSERT … SELECT (채택)</span><span class="bar-track"><i style="width:0.92%;background:#4a3aff"></i></span><b>130.4ms</b></div>
</figure>

| 방식 | 장점 | 걸리는 점 |
|---|---|---|
| JDBC Batch | 애플리케이션 코드 구조를 거의 그대로 둠 | 회원 목록을 애플리케이션으로 읽어 와야 함 |
| 다중 행 INSERT | 왕복 횟수가 크게 줄어듦 | 문장 길이 · 묶음 크기를 직접 관리 |
| **INSERT … SELECT** | DB가 회원 표를 직접 읽어 **한 문장**으로 저장 | 만든 알림의 ID를 하나씩 돌려받기 어려움 |

`INSERT … SELECT`의 단점은 생성된 ID를 못 받는다는 점이었다. 그래서 행사 알림에서 생성 키를 쓰는 곳이 있는지 코드와 통합 테스트로 확인했고, 쓰는 곳이 없어서 이 방식을 골랐다. 회원별 단건 알림과 사장님 실시간 알림(SSE) 경로는 기존 방식 그대로 뒀다.

```sql
-- NotificationService.notifyAssociationCouponOpened (최종)
INSERT INTO notification (recipient_type, recipient_id, type, payload, created_at, dedupe_key)
SELECT ?, a.id, ?, ?, ?, ?          -- payload · 생성 시각은 행사당 한 번만 계산
FROM account a
WHERE a.role = ?                    -- 손님 회원 전체
  AND NOT EXISTS (                  -- 같은 작업으로 이미 받은 회원은 건너뜀 (재시도 대비, 아래 참고)
      SELECT 1 FROM notification n
      WHERE n.recipient_type = ? AND n.recipient_id = a.id
        AND n.type = ? AND n.dedupe_key = ?)
```

### 2. 가장 빠른 방법이 만든 공유 잠금

빠른 방법을 고르고 나니 다른 기능이 막혔다. MySQL의 기본 격리 수준인 REPEATABLE READ에서는 `INSERT … SELECT`가 읽는 회원 행에 **공유 잠금**이 걸린다. 알림을 저장하는 동안 회원이 자기 정보를 수정하면 잠금을 기다리다 시간 초과로 실패했다.

| 선택지 | 판단 |
|---|---|
| 서비스 전체 격리 수준을 READ COMMITTED로 | 다른 트랜잭션의 동작까지 바뀌어서 제외 |
| 회원 목록을 먼저 읽고 다중 행 INSERT | 잠금은 피하지만 다시 SQL 여러 번 |
| **이 작업만 READ COMMITTED** | 회원을 읽을 때 잠금을 걸지 않음. 다른 작업은 기본값 유지 |

이 작업만 READ COMMITTED로 실행하자, 같은 상황에서 회원 수정이 0.899ms 만에 성공했다. 실제 JDBC 연결에서 행사 알림 작업만 READ COMMITTED이고 다른 작업은 기본 격리 수준인 것도 테스트로 확인했다.

```java
// AssociationCouponNotificationListener — 행사가 커밋된 뒤에만 실행된다
@TransactionalEventListener   // 기본값 AFTER_COMMIT: 행사가 롤백되면 알림 작업도 없다
void onOpened(AssociationCouponOpenedEvent e) {
    // INSERT SELECT의 회원 조회에 공유 잠금이 걸리지 않도록 이 작업만 READ COMMITTED
    tasks.runWithRetry("association-coupon-opened", e,
            TransactionDefinition.ISOLATION_READ_COMMITTED,
            () -> notifications.notifyAssociationCouponOpened(e.eventId()));
}
```

### 3. 실패해도 회원당 한 건

알림은 행사보다 덜 중요하지만, 회원마다 정확히 한 건이어야 한다. 팀이 기획 문서에서 정한 정책과 팀원의 공용 실행기 위에 다음처럼 연결했다.

- **커밋 뒤에만 시작** — `AFTER_COMMIT` 리스너라서 행사가 롤백되면 알림 작업 자체가 만들어지지 않는다.
- **별도 트랜잭션** — 공용 실행기가 새 트랜잭션(`REQUIRES_NEW`)에서 저장한다. 알림이 실패해도 이미 커밋된 행사와 공동기금은 그대로다.
- **일시적 오류만 재시도** — 잠금 대기 초과 · 교착 같은 오류일 때 1초 → 2초 → 4초(±20%) 간격으로 최대 3번 더 시도한다.
- **같은 키로 재시도** — 모든 시도가 같은 중복 방지 키를 쓰고, `NOT EXISTS`와 복합 UNIQUE `(recipient_type, recipient_id, type, dedupe_key)`가 회원당 1건을 보장한다. 앞 시도가 이미 커밋됐다면 그 사이 새로 가입한 회원만 더해진다.

**검증** ([#478](https://github.com/Leave-421/alley-crm/pull/478)) — 실제 행사 API를 호출하고, 첫 알림 저장 시도가 다른 트랜잭션의 행 잠금에 막혀 MySQL 오류 1205를 받도록 만들었다. 첫 시도는 롤백되고, 같은 키로 새 READ COMMITTED 트랜잭션이 실행돼 성공했다. 그 사이 커밋된 회원은 포함되고 커밋 전 회원은 빠졌으며 누락 · 중복은 0건이었다.

**대가** — 중복 방지를 넣자 알림 저장 평균이 53.8ms에서 98.2ms로 82% 늘었다. `EXPLAIN`으로 `NOT EXISTS`가 UNIQUE 인덱스를 타는 것을 확인했고, 재시도해도 알림이 두 번 가지 않는 쪽을 택했다.

## 결과

같은 조건(회원 1만 명, 각 20회)에서 기존 방식(A)과 최종 구현(C)을 비교했다.

| 지표 | Before (A) | After (C) | 변화 |
|---|---:|---:|---:|
| 알림 저장 평균 | 7,383.9ms | 98.2ms | **98.67% 감소** |
| 행사 커밋 → 알림 완료 p95 | 7,806.8ms | 115.5ms | 7.8초 → 0.12초 |
| 알림 저장 SQL | 20,001회 | **1회** | |
| 20회 DB CPU | 51.6 CPU-s | 4.4 CPU-s | 약 91.6% 감소 |
| 행사 API 평균 | 20.1ms | 21.8ms | 비슷함 (알림은 원래 응답 뒤에 처리) |

- 알림 1만 건을 저장하는 도중 들어온 예약 60건이 모두 성공했다. 예약 p95는 210ms에서 236ms로 늘었다.
- 기존 백엔드 테스트 913개가 모두 통과했다.

> 측정 환경: 로컬 MySQL 8.4.13 · Windows 11 · JVM 힙 512 MiB · 커넥션 풀 5 · 실행기 스레드 2, 준비 2회 뒤 순차 측정. 운영 DB(TiDB)의 수치는 아니다.

## 마치며

### 남은 과제

- **서버가 꺼지면 알림 작업이 사라질 수 있다.** 작업이 메모리 큐에만 있어서, 재시작 뒤 자동으로 다시 처리하지 않는다. 다음 단계는 알림 작업을 행사와 **같은 트랜잭션으로 DB에 기록**해 두고, 처리되지 않은 작업을 다시 실행하는 구조(트랜잭셔널 아웃박스)다. 배민 기술 블로그의 「회원시스템 이벤트기반 아키텍처 구축하기」([영문판](https://techblog.woowahan.com/10320/))도 같은 이유로 이벤트를 도메인과 같은 DB에 저장하고, 발행되지 않은 이벤트를 다시 발행한다.
- **중복 방지는 작업 단위다.** 같은 이벤트가 별도 작업으로 다시 들어오면 새 키를 쓰므로 전역 멱등성은 보장하지 않는다.
- **회원 수가 훨씬 커지면** 한 문장이 오래 걸리는 트랜잭션이 된다. 그때는 회원 범위를 나눠 여러 번 저장하는 방식을 다시 비교해야 한다.

### 배운 점

- 가장 빠른 방법을 고른 뒤에도, 그 방법이 **다른 기능에 거는 잠금**까지 같이 재야 한다.
- 격리 수준은 서비스 전체가 아니라 **작업 하나 단위로** 정할 수 있다.
- 수치를 낼 때는 측정 조건(버전 · 커밋 · 환경)을 함께 남겨야 다른 사람이 다시 잴 수 있다.
