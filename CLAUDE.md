# CLAUDE.md — 포트폴리오 사이트 작업 가이드

이 저장소는 정주희의 포트폴리오(https://jhee0209.github.io)다. 홈 · 프로젝트 · 포트폴리오용 Tech Blog · About으로 이루어진다.

---

## 1. 글을 어디에 쓰는가

| 글 | 저장소 |
|----|--------|
| 공부 기록 — 개념 정리, 트러블슈팅 (`/note`, `/trouble`, `/learn`) | **my-blog** (https://github.com/JHee0209/my-blog). 이 저장소에 쓰지 않는다 |
| 포트폴리오용 글 — 프로젝트에서 고민한 문제, 설계 결정, 해결 과정 | 이 저장소의 `_posts/` |

공부 기록을 써 달라고 하면 my-blog 저장소에서 작업한다.

---

## 2. 포트폴리오용 Tech Blog 글

- 작성자가 실제로 한 일과 이해한 것을 바탕으로 정리한다. 글을 대신 지어내지 않는다.
- 수치 · 결과는 PR · README · 발표 자료로 확인되는 것만 쓴다. 측정하지 않은 것은 측정하지 않았다고 쓴다.
- 내가 한 일과 팀이 한 일을 구분한다.
- 본문 첫 문단이 목록의 요약으로 쓰이므로, 첫 문단에 이 글이 무엇을 다루는지 한두 문장으로 쓴다.

### Front Matter

```yaml
---
layout: post
title: "글 제목"
description: 목록과 글 머리에 나오는 한 문장 요약
date: 2026-12-20 21:00:00 +0900
project: LOCORI            # _projects의 title과 똑같이. 목록의 프로젝트 탭 · 색 · 로고가 여기서 정해진다
topic: MySQL               # 목록의 「프로젝트 / 기술 분류」. 글에서 실제로 다룬 기술만
tags: [MySQL, Spring]
thumbnail: /assets/images/blog/파일.png   # 선택. 없으면 프로젝트 색 + 로고 칸으로 대신 보인다
thumbnail_width: 1804
thumbnail_height: 872
thumbnail_alt: 썸네일 설명
summary:                   # 글 맨 위 요약 3줄
  - label: 문제
    text: …
  - label: 해결
    text: …
  - label: 결과
    text: …
role: "내 역할과 PR 링크"
---
```

`area:`와 `_data/blog_areas.yml`은 더 이상 쓰지 않는다. 목록의 프로젝트 이름 색은 `_projects/*.md`의 `blog_color`(없으면 `accent`)를 쓴다.

파일 이름은 `_posts/YYYY-MM-DD-영문-제목.md`.

---

## 3. 포트폴리오 프로젝트

프로젝트 페이지는 `_projects/이름.md` 하나로 만든다. Front Matter 양식은 `README.md`의 「프로젝트 추가하기」를 따른다.

- 수치와 역할은 발표 자료 · PR · README에 있는 것만 쓴다. 없는 성과를 만들지 않는다.
- 내가 한 일과 팀이 한 일을 구분해서 쓴다. 팀 전체 수치에는 "팀 전체"라고 밝힌다.
- 한계와 측정하지 않은 것도 함께 적는다.
- `architecture:` 구조도의 `mine:` 표시는 팀 역할 분담표 · 개인 발표 자료 · 본인 PR로 확인되는 것만 단다. 다른 팀원 영역을 일부 고쳤다면 `part`로 표시한다.

---

## 4. 사이트 문구와 커밋

- 사이트 문구에 "부트캠프"를 쓰지 않는다. (About 「현재 진행 중」 카드는 예외로 그대로 둔다)
- 백엔드 / 프론트엔드 중 하나로 한정하는 소개 문구를 쓰지 않는다.
- Skills에는 직접 맡아 쓴 기술만 넣는다.
- 커밋 작성자는 `zoohi <dodyo0293@gmail.com>`. 커밋 메시지와 사이트 어디에도 AI 작성자 표기(Co-Authored-By 등)를 넣지 않는다.
