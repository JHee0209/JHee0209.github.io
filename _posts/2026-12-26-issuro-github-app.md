---
layout: post
title: "권한을 줄이려다 구조를 바꿨다 — OAuth App에서 GitHub App으로"
description: 읽기만 하는 서비스가 쓰기 권한을 받지 않도록 로그인 구조를 바꾸고, 그 과정의 보안 구멍과 배포 실패까지 정리했다
date: 2026-12-26 00:40:00 +0900
project: IssuRO
topic: OAuth
tags: [GitHub App, OAuth, 보안, Vercel]
thumbnail: /assets/images/blog/issuro-github-app.png
thumbnail_width: 1805
thumbnail_height: 871
thumbnail_alt: GitHub 출입증과 보라색 보안 방패 일러스트
key: "쓰기 → 읽기 전용"
key_label: 저장소 권한
summary:
  - label: 문제
    text: 비공개 저장소를 보여 주려면 OAuth App은 쓰기까지 포함한 repo 권한이 필요했고, 조직의 OAuth 접근 제한으로 목록에서 빠지기도 했다.
  - label: 해결
    text: 사용자가 고른 저장소만 읽기 전용으로 받는 GitHub App으로 바꾸고, state 없는 설치 콜백은 암호화 표시 쿠키로 막았다.
  - label: 결과
    text: 비공개 저장소를 읽기 전용으로 조회. 함수 13개로 멈춘 배포는 6개로 합치고, 12개를 넘으면 CI가 실패하도록 고정했다.
role: "1인 프로젝트 — 설계 · 구현 · 테스트 · 배포 전부 ([#7](https://github.com/JHee0209/IssuRO/pull/7) · [#8](https://github.com/JHee0209/IssuRO/pull/8) · [#10](https://github.com/JHee0209/IssuRO/pull/10) · [#11](https://github.com/JHee0209/IssuRO/pull/11) · [#12](https://github.com/JHee0209/IssuRO/pull/12))"
---


IssuRO는 GitHub 이슈를 담당자별 지하철 노선도로 보여 주는 서비스다. 조회 한도 때문에 GitHub 로그인을 붙였고, 비공개 저장소를 보여 주려다 OAuth App으로는 쓰기 권한까지 받아야 한다는 걸 알게 됐다. 읽기만 하는 서비스가 쓰기 권한을 받지 않도록 GitHub App으로 바꾼 과정과, 그 과정에서 생긴 배포 실패까지 정리한다.


## 문제

### 같은 와이파이에서 나눠 쓰는 시간당 60번

처음 버전은 서버 없는 정적 웹이었다. 브라우저가 GitHub API를 직접 불러 이슈 · PR · 브랜치를 읽었다.

GitHub는 로그인하지 않은 조회를 **공인 IP마다 시간당 60번**으로 제한한다. 같은 와이파이를 쓰는 사람들은 공인 IP가 같아서 이 한도를 나눠 쓴다. 여러 팀이 한 공간에서 노선도를 열면 금방 바닥날 수 있었다.

### OAuth 로그인으로 한도는 풀렸지만

로그인하면 서버(Vercel Functions)가 그 사람의 계정으로 대신 조회하게 했다. 한도는 각자 시간당 5,000번이 된다.

- 로그인할 때 `state`와 PKCE(S256)를 확인한다.
- Access · Refresh Token은 iron-session으로 암호화한 `HttpOnly` · `Secure` · `SameSite=Strict` 쿠키에만 둔다. 브라우저 JavaScript는 토큰을 읽을 수 없다.
- 권한(scope)은 처음엔 하나도 요청하지 않았고, 내가 속한 조직을 목록에 보여 주려고 `read:org` 하나만 더했다.

여기서 두 가지가 막혔다.

1. **비공개 저장소.** OAuth App이 저장소의 이슈 · PR을 읽으려면 `repo` 권한이 필요하다. `repo`는 읽기만이 아니라 **쓰기까지** 포함한다. 노선도를 보여 주기만 하는 서비스가 사용자의 저장소를 고칠 수 있는 권한을 받게 된다.
2. **조직이 안 보인다.** 조직이 OAuth App 접근 제한을 켜 두면 관리자가 승인하기 전까지 그 조직이 목록에 나오지 않는다. 새로 만든 조직은 이 제한이 기본으로 켜져 있다.

## 해결 과정

### 1. 선택지 비교

| 방법 | 비공개 저장소 | 받는 권한 | 범위를 누가 정하나 | 막히는 점 |
|---|---|---|---|---|
| OAuth App (`read:org`만) | 못 봄 | 조직 목록 읽기 | — | 비공개 저장소 불가 |
| OAuth App + `repo` | 봄 | **쓰기 포함** 모든 저장소 | 앱이 정한 scope 전체 | 읽기 서비스에 과한 권한 |
| 개인 토큰 직접 입력 | 봄 | 사용자가 고른 읽기 권한 | 사용자 | 토큰 만들기가 어렵고, 토큰이 브라우저에 남음 |
| **GitHub App** | 봄 | 이슈 · PR · 코드 **읽기 전용** | **사용자가 설치할 때 고른 저장소만** | 조직 비공개 저장소는 조직 쪽 설치 · 승인 필요 |

GitHub 공식 문서도 세분화된 권한, 앱이 접근할 저장소를 사용자가 고를 수 있다는 점, 수명이 짧은 토큰을 이유로 OAuth App보다 GitHub App을 권장한다. ([About GitHub Apps and OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps))

### 2. GitHub App으로 바꾸기

권한은 Contents · Issues · Pull requests를 모두 **Read-only**로만 받았다. 로그인 토큰은 수명이 짧아서 서버가 Refresh Token으로 갱신하고, 한 번 로그인하면 약 6개월 유지된다.

바꾸고 나서 실제로 써 보니 흐름에서 문제가 연달아 나왔다.

| 문제 | 원인 | 고친 방법 |
|---|---|---|
| 로그인해도 조직 저장소가 안 나옴 (#10) | 앱이 내 계정에만 설치됨. 설치 화면(`installations/new`)이 계정 고르기를 건너뛰는 경우가 있었음 | 설치 링크를 `installations/select_target`으로 바꿔 계정 · 조직을 항상 고르게 함 |
| 조직 멤버가 「설치 요청」 후 돌아오면 엉뚱한 노선도가 열림 (#10) | 이때 GitHub는 `installation_id` 없이 `setup_action=request`로 돌려보냄 | 요청 안내를 보여 주고 목록만 열기. 방금 설치한 곳을 정확히 찾았을 때만 이동 |
| 연결하지 않은 공개 저장소가 안 보임 (#10) | 설치된 곳의 저장소만 불러왔음 | 사용자 토큰으로 공개 저장소도 함께 불러오고, 겹치면 한 번만 표시 |
| 로그인과 설치가 두 단계로 나뉘어 번거로움 (#11) | 로그인 따로, 설치 따로 | 「GitHub로 로그인」 하나로 GitHub의 조직 · 저장소 고르기까지 이어지게 함 |

### 3. state 없는 설치 콜백 막기

마지막 흐름에는 보안 문제가 하나 있었다. **설치 화면에서 돌아오는 콜백에는 GitHub가 `state`를 주지 않는다.** 그대로 로그인시키면 IssuRO가 시작하지 않은 흐름(다른 곳에서 보낸 설치 링크 등)으로도 로그인 세션이 생길 수 있다. 그래서 IssuRO가 이 브라우저를 설치 화면으로 보냈다는 표시(10분짜리 암호화 쿠키)가 있을 때만 로그인시키고, 표시가 없으면 보통 로그인(PKCE · state)으로 돌려보냈다.

```js
// api/auth/callback.js — 설치 화면에서 돌아왔고 state가 없을 때
if (fromInstall && !p.has('state')) {
  const code = p.get('code') || '';
  // IssuRO가 설치 화면으로 보낸 브라우저(표시 쿠키)가 아니면 로그인시키지 않는다
  // → 화면이 보통 로그인(PKCE · state)으로 이어 준다
  if (!tx || tx.kind !== 'install' || !code || code.length > 200)
    return redirect(withInstall(tx ? tx.ret : '/'), clear);
  const ex = await exchangeInstallCode(cfg, code);
  // … 토큰을 받아 사용자 확인 뒤 암호화 세션 쿠키 발급
}
```

### 4. 배포가 멈췄다 — 서버 함수 13개

#11을 머지하자 Vercel 배포가 실패했다. Vercel 무료(Hobby) 플랜은 배포 하나에 서버 함수를 **12개까지** 허용하는데, 설치 화면으로 보내는 함수(`api/auth/install.js`)가 늘면서 13개가 됐다.

- `api/github/` 아래 조회 함수 8개(이슈 · 브랜치 · 내 저장소 · 공개 저장소 · 조직 · 조직 저장소 · 설치 목록 · 설치 저장소)를 동적 경로 `api/github/[kind].js` **하나로 합쳤다.** 함수는 6개가 됐고, 주소와 동작은 그대로다.
- 같은 일이 다시 생기지 않도록, 함수가 12개를 넘으면 **CI에서 바로 실패하는 테스트**를 넣었다.

```js
// tests/api.test.mjs
test('배포 한도: Vercel Hobby 요금제는 함수 12개까지, 모르는 조회 주소는 404', async () => {
  const n = readdirSync(new URL('../api/', import.meta.url), { recursive: true })
    .filter((f) => String(f).endsWith('.js')).length;
  assert.ok(n <= 12, `api/ 함수가 ${n}개예요 (최대 12개)`);
  assert.equal((await fetch(APP + '/api/github/nope')).status, 404);
});
```

## 결과

| | Before | After |
|---|---|---|
| 조회 한도 | 공인 IP마다 시간당 60번 (같은 와이파이끼리 나눔) | 로그인한 계정마다 시간당 5,000번 |
| 비공개 저장소 | 볼 수 없음 (보려면 쓰기 포함 `repo` 필요) | 사용자가 고른 저장소만 **읽기 전용** |
| 토큰 위치 | — | 서버의 암호화 쿠키 (브라우저 JS에서 읽을 수 없음) |
| 서버 함수 | 13개 (배포 실패) | 6개, 12개를 넘으면 CI 실패 |
| 테스트 | — | 단위 · API 26개, 브라우저 121개 통과 (#12 기준) |

응답 시간 같은 사용 지표는 따로 재지 않았다.

## 마치며

### 남은 과제

- **조직의 비공개 저장소**는 조직 관리자가 IssuRO를 설치하거나 설치 요청을 승인해야 보인다. 멤버는 설치 요청까지만 할 수 있다.
- **조회는 사용자 토큰 기준**이라 한 사람이 시간당 5,000번을 쓴다. 한 팀이 같은 저장소를 동시에 많이 열면 각자 한도를 쓰게 되므로, 그때는 서버 쪽에서 저장소 단위로 결과를 잠시 저장해 나눠 쓰는 방식을 검토해야 한다.
- **함수 수 제한**은 경로를 합쳐서 피했지만, 기능이 더 늘면 플랜 변경이나 서버 구조를 다시 정해야 한다.

### 배운 점

- 「기능이 되는가」보다 **「어떤 권한을 받는가」를 먼저 정하니** 인증 구조 자체가 바뀌었다.
- 외부 서비스가 돌려주는 값(설치 콜백의 `state` 없음, `setup_action=request`)은 문서보다 실제 흐름에서 먼저 드러났다. 경우마다 테스트를 남겨 두는 것이 다음 수정을 쉽게 했다.
- 플랫폼 제한(함수 12개)은 기억에 맡기지 않고 **테스트로 고정**했다.
