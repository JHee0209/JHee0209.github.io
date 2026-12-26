---
layout: default
title: About
permalink: /about/
---

<style>
/* =========================================================
   About Page
   ========================================================= */

.ab-page {
  position: relative;
  min-height: calc(100vh / var(--z, 1));
  padding: 4.5rem 1.5rem 5rem;
  overflow: hidden;
}

/* ---- 배경: 컨테이너를 뚫고 화면 폭 전체 ---- */

.ab-bg {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: calc(100vw / var(--z, 1));
  height: 100%;
  min-height: calc(100vh / var(--z, 1));
  z-index: 0;
  pointer-events: none;
  background:
    radial-gradient(900px 520px at 12% 8%, rgba(126, 110, 255, 0.13), transparent 62%),
    radial-gradient(760px 480px at 88% 4%, rgba(150, 130, 255, 0.11), transparent 60%),
    radial-gradient(880px 560px at 78% 96%, rgba(120, 100, 255, 0.13), transparent 62%),
    linear-gradient(175deg, #f6f5ff 0%, #f9f8ff 42%, #f4f2ff 100%);
}

.ab-bg::before {
  content: "";
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(rgba(106, 90, 255, 0.10) 1px, transparent 1px);
  background-size: 22px 22px;
  mask-image: radial-gradient(70% 60% at 50% 30%, transparent 30%, #000 100%);
  -webkit-mask-image: radial-gradient(70% 60% at 50% 30%, transparent 30%, #000 100%);
  opacity: 0.6;
}

.ab-inner {
  position: relative;
  z-index: 1;
  max-width: 1180px;
  margin: 0 auto;
}

/* ---- 등장 애니메이션 ---- */

.ab-rise {
  opacity: 0;
  transform: translateY(18px);
  animation: abRise 0.75s cubic-bezier(0.22, 0.68, 0.24, 1) forwards;
}

@keyframes abRise {
  to { opacity: 1; transform: translateY(0); }
}

.d1 { animation-delay: 0.05s; }
.d2 { animation-delay: 0.15s; }
.d3 { animation-delay: 0.25s; }
.d4 { animation-delay: 0.35s; }
.d5 { animation-delay: 0.45s; }
.d6 { animation-delay: 0.55s; }
.d7 { animation-delay: 0.65s; }

/* =========================================================
   Hero
   ========================================================= */

.ab-hero {
  position: relative;
  display: grid;
  grid-template-columns: 1fr 1.25fr 1fr;
  align-items: center;
  gap: 1.5rem;
  min-height: 420px;
  margin-bottom: 4rem;
}

/* 궤도 */

.ab-orbit {
  position: absolute;
  left: 50%;
  top: 52%;
  width: 660px;
  height: 280px;
  transform: translate(-50%, -50%) rotate(-9deg);
  border: 1px solid rgba(106, 90, 255, 0.16);
  border-radius: 50%;
  pointer-events: none;
  animation: abSpin 46s linear infinite;
}

.ab-orbit::before,
.ab-orbit::after {
  content: "";
  position: absolute;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #a396ff;
  box-shadow: 0 0 0 4px rgba(163, 150, 255, 0.16);
}

.ab-orbit::before { left: 4%;  top: 34%; }
.ab-orbit::after  { right: 6%; bottom: 30%; }

@keyframes abSpin {
  from { transform: translate(-50%, -50%) rotate(-9deg); }
  to   { transform: translate(-50%, -50%) rotate(351deg); }
}

/* ---- 가운데 프로필 ---- */

.ab-center {
  position: relative;
  z-index: 2;
  text-align: center;
}

.ab-hi {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  margin-bottom: 1.1rem;
  padding: 0.4rem 0.95rem;
  border: 1px solid rgba(106, 90, 255, 0.18);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(8px);
  color: #6758df;
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.1em;
}

.ab-name {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  margin: 0;
  color: #15141b;
  font-size: 2.9rem;
  font-weight: 800;
  letter-spacing: -0.045em;
  line-height: 1.15;
}

.ab-wave {
  display: inline-block;
  font-size: 1.9rem;
  transform-origin: 70% 80%;
  animation: abWave 2.8s ease-in-out infinite;
}

@keyframes abWave {
  0%, 60%, 100% { transform: rotate(0deg); }
  68% { transform: rotate(14deg); }
  76% { transform: rotate(-8deg); }
  84% { transform: rotate(12deg); }
  92% { transform: rotate(-4deg); }
}

.ab-role {
  margin: 0.85rem 0 0;
  color: #6355d6;
  font-size: 0.92rem;
  font-weight: 600;
}

.ab-intro {
  max-width: 430px;
  margin: 1.6rem auto 0;
  color: #423f52;
  font-size: 0.98rem;
  line-height: 1.9;
  font-weight: 500;
}

.ab-intro .mk {
  color: #b6adff;
  font-size: 1.1rem;
  vertical-align: -0.1em;
}

.ab-rule {
  width: 42px;
  height: 2px;
  margin: 1.5rem auto 0;
  border-radius: 2px;
  background: #c6bfff;
}

/* ---- 좌우 카드 ---- */

.ab-side {
  position: relative;
  z-index: 3;
}

.ab-code-card {
  position: relative;
  z-index: 1;
  border-radius: 16px;
  background: #191826;
  box-shadow:
    0 22px 50px rgba(50, 40, 120, 0.22),
    0 0 0 1px rgba(255, 255, 255, 0.06) inset;
  overflow: hidden;
  transform: rotate(-2.5deg);
  transition: transform 0.35s ease, box-shadow 0.35s ease;
  animation: abFloatA 7s ease-in-out infinite;
}

.ab-code-card:hover {
  transform: rotate(0deg) translateY(-6px);
  box-shadow: 0 28px 60px rgba(50, 40, 120, 0.28);
}

.ab-code-bar {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.6rem 0.8rem;
  background: rgba(255, 255, 255, 0.04);
}

.ab-code-bar i {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  display: block;
}
.ab-code-bar i:nth-child(1) { background: #ff5f57; }
.ab-code-bar i:nth-child(2) { background: #febc2e; }
.ab-code-bar i:nth-child(3) { background: #28c840; }

.ab-code {
  padding: 1.1rem 1.2rem 1.3rem;
  color: #d9d5ff;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.7rem;
  line-height: 1.95;
  text-align: left;
  white-space: pre;
}

.ab-code .cm { color: #6f6b87; }
.ab-code .kw { color: #a99cff; }
.ab-code .st { color: #8ce0c0; }
.ab-code .wh { color: #f3f2ff; }

/* 떠다니는 배지 */

.ab-chip {
  position: absolute;
  z-index: 5;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.82);
  border: 1px solid rgba(106, 90, 255, 0.14);
  box-shadow: 0 12px 28px rgba(60, 50, 130, 0.12);
  backdrop-filter: blur(10px);
  color: #6352e8;
  font-family: ui-monospace, monospace;
  font-weight: 700;
}

/* 코드 배지: 코드 카드 앞쪽(왼쪽 위) */
.ab-chip.code {
  width: 54px;
  height: 54px;
  top: -22px;
  right: -20px;
  font-size: 0.88rem;
  transform: rotate(8deg);
  animation: abFloatB 5.5s ease-in-out infinite;
}

/* 노트북 배지: 체크리스트 카드 쪽 */
.ab-chip.laptop {
  width: 52px;
  height: 52px;
  bottom: -20px;
  left: -18px;
  transform: rotate(-6deg);
  animation: abFloatB 6.5s ease-in-out infinite 0.6s;
}

.ab-chip.laptop svg { width: 22px; height: 22px; }

@keyframes abFloatA {
  0%, 100% { translate: 0 0; }
  50% { translate: 0 -9px; }
}

@keyframes abFloatB {
  0%, 100% { translate: 0 0; }
  50% { translate: 0 -12px; }
}

/* 체크리스트 카드 */

.ab-check-card {
  position: relative;
  z-index: 1;
  padding: 1.4rem 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.9);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.62);
  box-shadow:
    0 18px 45px rgba(60, 50, 130, 0.09),
    inset 0 1px 0 rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(14px);
  transform: rotate(2.5deg);
  transition: transform 0.35s ease, box-shadow 0.35s ease;
  animation: abFloatA 7.5s ease-in-out infinite 0.8s;
}

.ab-check-card:hover {
  transform: rotate(0deg) translateY(-6px);
  box-shadow: 0 26px 55px rgba(60, 50, 130, 0.14);
}

.ab-check {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  margin: 0.7rem 0;
  color: #3a3747;
  font-size: 0.82rem;
  font-weight: 500;
}

.ab-check:first-child { margin-top: 0; }
.ab-check:last-child { margin-bottom: 0; }

.ab-tick {
  flex: none;
  width: 19px;
  height: 19px;
  border-radius: 6px;
  background: #6b5aff;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 3px 8px rgba(107, 90, 255, 0.32);
}

.ab-tick svg { width: 11px; height: 11px; }

/* =========================================================
   특성 카드 3개
   ========================================================= */

.ab-traits {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.1rem;
  margin-bottom: 3.2rem;
}

.ab-trait {
  padding: 1.7rem 1.4rem;
  text-align: center;
  border: 1px solid rgba(255, 255, 255, 0.9);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.6);
  box-shadow:
    0 14px 38px rgba(60, 50, 130, 0.07),
    inset 0 1px 0 rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  transition: transform 0.28s ease, box-shadow 0.28s ease;
}

.ab-trait:hover {
  transform: translateY(-6px);
  box-shadow: 0 22px 48px rgba(60, 50, 130, 0.12);
}

.ab-trait-icon {
  width: 46px;
  height: 46px;
  margin: 0 auto 1rem;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(145deg, #ece8ff, #ddd6ff);
  color: #5b4ae0;
}

.ab-trait-icon svg { width: 21px; height: 21px; }

.ab-trait h3 {
  margin: 0 0 0.55rem;
  color: #23212c;
  font-size: 0.92rem;
  font-weight: 700;
}

.ab-trait p {
  margin: 0;
  color: #6d6979;
  font-size: 0.78rem;
  line-height: 1.75;
}

/* =========================================================
   Tech Stack
   ========================================================= */

.ab-stack-wrap {
  position: relative;
  padding: 1.6rem 1.5rem 1.7rem;
  margin-bottom: 3.2rem;
  border: 1.5px dashed rgba(122, 106, 255, 0.32);
  border-radius: 26px;
  background: rgba(255, 255, 255, 0.4);
  text-align: center;
}

.ab-stack-title {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  margin: 0 0 1.3rem;
  color: #2b2836;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: -0.01em;
}

.ab-stack-title svg {
  width: 16px;
  height: 16px;
  color: #7f6dff;
}

.ab-stack {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.7rem;
}

.ab-tech {
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  padding: 0.6rem 1.1rem 0.6rem 0.75rem;
  border: 1px solid #eceaf6;
  border-radius: 999px;
  background: #fff;
  box-shadow: 0 6px 18px rgba(50, 42, 110, 0.06);
  color: #262430;
  font-size: 0.84rem;
  font-weight: 600;
}

.ab-skill-lead {
  margin: -0.6rem 0 1.4rem;
  color: #8a869a;
  font-size: 0.82rem;
}

.ab-skills {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.9rem;
  text-align: left;
}

.ab-skill-row {
  padding: 1rem 1.1rem 1.1rem;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.75);
  border: 1px solid #eceaf6;
  transition: background 0.2s, border-color 0.2s, box-shadow 0.2s;
}

/* hover는 세부 기술이 아니라 네 영역 단위로 */
.ab-skill-row:hover { background: #f1edff; border-color: #a99bff; box-shadow: 0 10px 26px rgba(90, 70, 210, 0.13); }
.ab-skill-name { transition: color 0.2s; }
.ab-skill-row:hover .ab-skill-name { color: #5b46e6; }

.ab-skill-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.6rem;
  margin-bottom: 0.75rem;
}

.ab-skill-name {
  color: #2b2836;
  font-size: 0.92rem;
  font-weight: 800;
}

.ab-skill-from {
  color: #a09cb0;
  font-size: 0.72rem;
  font-weight: 500;
}

.ab-skills .ab-stack { justify-content: flex-start; gap: 0.45rem; }
.ab-skills .ab-tech { padding: 0.45rem 0.85rem; font-size: 0.8rem; box-shadow: none; }

/* =========================================================
   정보 카드 3개
   ========================================================= */

.ab-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.1rem;
}

.ab-card {
  position: relative;
  padding: 1.5rem 1.5rem 1.6rem;
  border: 1px solid rgba(255, 255, 255, 0.9);
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.66);
  box-shadow:
    0 14px 38px rgba(60, 50, 130, 0.07),
    inset 0 1px 0 rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  overflow: hidden;
  transition: transform 0.28s ease, box-shadow 0.28s ease;
}

.ab-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 22px 48px rgba(60, 50, 130, 0.12);
}

.ab-card::before {
  content: "";
  position: absolute;
  width: 130px;
  height: 130px;
  right: -48px;
  top: -48px;
  border-radius: 50%;
  background: rgba(106, 90, 255, 0.05);
}

.ab-card-head {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1.1rem;
}

.ab-card-head svg {
  width: 17px;
  height: 17px;
  color: #6b5aff;
  flex: none;
}

.ab-card-head h3 {
  margin: 0;
  color: #23212c;
  font-size: 0.9rem;
  font-weight: 700;
}

/* 관심 분야 */

.ab-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
}

.ab-tag {
  padding: 0.42rem 0.85rem;
  border-radius: 999px;
  background: #f1eeff;
  color: #5b4ae0;
  font-size: 0.74rem;
  font-weight: 600;
  transition: background 0.2s ease, color 0.2s ease, transform 0.2s ease;
}

.ab-tag:hover {
  background: #6b5aff;
  color: #fff;
  transform: translateY(-2px);
}

.ab-note {
  margin: 1.1rem 0 0;
  color: #a49fb4;
  font-size: 0.72rem;
  font-style: italic;
}

/* 진행 중 타임라인 */

.ab-steps {
  position: relative;
  padding-left: 1.1rem;
}

.ab-steps::before {
  content: "";
  position: absolute;
  left: 4px;
  top: 6px;
  bottom: 6px;
  width: 1px;
  background: #e2ddf8;
}

.ab-step {
  position: relative;
  padding: 0 0 1rem 0.95rem;
}

.ab-step:last-child { padding-bottom: 0; }

.ab-step::before {
  content: "";
  position: absolute;
  left: -1px;
  top: 5px;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #cdc6f2;
}

.ab-step.now::before {
  background: #6b5aff;
  box-shadow: 0 0 0 4px rgba(107, 90, 255, 0.16);
}

.ab-step .ab-step-title {
  margin: 0;
  color: #37343f;
  font-size: 0.8rem;
  font-weight: 600;
}

.ab-step .ab-step-desc {
  display: block;
  margin-top: 0.22rem;
  color: #9b97a6;
  font-size: 0.71rem;
  font-weight: 400;
}

/* 이 블로그에서는 */

.ab-list {
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
}

.ab-list > div {
  display: flex;
  align-items: flex-start;
  gap: 0.55rem;
  color: #4b4855;
  font-size: 0.79rem;
  line-height: 1.6;
}

.ab-list svg {
  flex: none;
  width: 14px;
  height: 14px;
  margin-top: 0.18rem;
  color: #7565f2;
}

/* =========================================================
   연락처 · 이력서
   ========================================================= */

.ab-contact {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  margin-top: 1.1rem;
  padding: 0.95rem 1.4rem;
  border-radius: 18px;
  background: linear-gradient(120deg, #4a3aff, #7b6cf6);
  color: #fff;
  box-shadow: 0 16px 36px rgba(74, 58, 255, 0.25);
}
.ab-ct-text h2 { margin: 0; font-size: 1.12rem; font-weight: 800; letter-spacing: -0.02em; }
.ab-ct-text p { margin: 0.25rem 0 0; font-size: 0.88rem; opacity: 0.9; word-break: keep-all; }
.ab-ct-links { display: flex; gap: 0.6rem; }
.ab-ct-links a {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  padding: 0.5rem 0.95rem;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
  text-decoration: none;
  transition: background 0.2s, color 0.2s;
}
.ab-ct-links a:hover { background: #fff; color: #5140e6; }
.ab-ct-links a:focus-visible { outline: 2px solid #fff; outline-offset: 2px; }
.ab-ct-links svg { flex: none; width: 22px; height: 22px; }
.ab-ct-links b { display: block; font-size: 0.92rem; line-height: 1.3; }
.ab-ct-links small { display: block; margin-top: 0.1rem; font-size: 0.76rem; opacity: 0.9; }
.ab-step-link { display: table; margin-top: 0.15rem; color: #5b4ae0; font-size: 0.8rem; font-weight: 600; text-decoration: none; }
.ab-step-link:hover { text-decoration: underline; text-underline-offset: 3px; }
@media (max-width: 860px) {
  .ab-contact { flex-direction: column; align-items: stretch; }
  .ab-ct-links { flex-direction: column; }
}

/* =========================================================
   맨 아래 문장
   ========================================================= */

.ab-quote {
  margin-top: 3.4rem;
  text-align: center;
}

.ab-quote p {
  display: inline-block;
  margin: 0;
  padding-bottom: 0.3rem;
  color: #5d5490;
  font-size: 0.88rem;
  font-weight: 500;
  background: linear-gradient(transparent 62%, rgba(151, 134, 255, 0.28) 62%);
}

/* =========================================================
   Responsive
   ========================================================= */

@media (max-width: 900px) {
  .ab-hero {
    grid-template-columns: 1fr;
    gap: 2.5rem;
    min-height: auto;
  }
  .ab-center { order: -1; }
  .ab-orbit { display: none; }
  .ab-code-card,
  .ab-check-card {
    max-width: 460px;
    margin: 0 auto;
    transform: none;
    animation: none;
  }
  .ab-chip.code { right: 0; top: -20px; }
  .ab-chip.laptop { left: 0; bottom: -18px; }
  .ab-traits,
  .ab-grid { grid-template-columns: 1fr; }
}

@media (max-width: 600px) {
  .ab-skills { grid-template-columns: 1fr; }
  .ab-page { padding: 3rem 1.15rem 4rem; }
  .ab-name { font-size: 2.05rem; }
  .ab-wave { font-size: 1.5rem; }
  .ab-intro { font-size: 0.9rem; }
  .ab-stack-wrap { border-radius: 20px; padding: 1.3rem 1rem 1.4rem; }
  .ab-chip.code,
  .ab-chip.laptop { width: 44px; height: 44px; }
}

@media (prefers-reduced-motion: reduce) {
  .ab-rise { opacity: 1; transform: none; animation: none; }
  .ab-orbit,
  .ab-wave,
  .ab-code-card,
  .ab-check-card,
  .ab-chip { animation: none; }
}

/* ---- 핵심역량: 근거 한 줄 ---- */
.ab-sec-h { display: flex; justify-content: center; margin-bottom: 1.1rem; }
.ab-trait { display: flex; flex-direction: column; align-items: center; }
.ab-trait h3 { font-size: 0.98rem; word-break: keep-all; }
.ab-trait p { margin-bottom: 0; }
.ab-proof { display: block; width: 100%; margin-top: 0.45rem; padding: 0.55rem 0.75rem; border-radius: 12px; background: rgba(241, 238, 255, 0.75);
  color: #4b475f; font-size: 0.76rem; line-height: 1.5; text-align: left; text-decoration: none; word-break: keep-all; transition: background .2s; }
.ab-trait p + .ab-proof { margin-top: auto; }
.ab-proof b { margin-right: 0.35rem; color: #5b4ae0; font-weight: 800; }
.ab-proof:hover { background: #e8e3ff; }

/* ---- 학력 · 교육 · 자격증 ---- */
.ab-career { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.1rem; margin-bottom: 3.2rem; }
.ab-cv-list { margin: 0; padding: 0; list-style: none; }
.ab-cv-list li { display: flex; align-items: center; justify-content: space-between; gap: 1rem; padding: 0.8rem 0; border-top: 1px solid #efedf7; }
.ab-cv-list li:first-child { border-top: 0; padding-top: 0.2rem; }
.ab-cv-main b { display: block; color: #23212c; font-size: 0.9rem; font-weight: 700; }
.ab-cv-main small { display: block; margin-top: 0.15rem; color: #8a869a; font-size: 0.75rem; }
.ab-cv-date { flex: none; color: #6d6979; font-size: 0.8rem; font-weight: 600; font-variant-numeric: tabular-nums; }
.ab-cv-date.is-now { padding: 0.2rem 0.6rem; border-radius: 999px; background: #efeaff; color: #5b4ae0; font-size: 0.74rem; }

.ab-cv-sub { margin: 1.1rem 0 0.5rem; padding-top: 1rem; border-top: 1px dashed #e4e0f3; color: #8a869a; font-size: 0.74rem; font-weight: 700; letter-spacing: 0.02em; }
/* 학력 · 자격증 · 관심 있는 분야 카드는 마우스를 올려도 반응하지 않는다 */
.ab-card.ab-cv, .ab-card.ab-still { transition: none; }
.ab-card.ab-cv:hover, .ab-card.ab-still:hover { transform: none; box-shadow: 0 14px 38px rgba(60, 50, 130, 0.07), inset 0 1px 0 rgba(255, 255, 255, 0.9); }
.ab-still .ab-tag { transition: none; }
.ab-still .ab-tag:hover { background: #f1eeff; color: #5b4ae0; transform: none; }
@media (max-width: 860px) { .ab-career { grid-template-columns: 1fr; } }
</style>


<div class="ab-page">

  <div class="ab-bg" aria-hidden="true"></div>

  <div class="ab-inner">

    <!-- ============ HERO ============ -->

    <section class="ab-hero">

      <div class="ab-orbit" aria-hidden="true"></div>

      <!-- 왼쪽: 코드 카드 -->
      <div class="ab-side ab-rise d2">

        <span class="ab-chip code" aria-hidden="true">&lt;/&gt;</span>

        <div class="ab-code-card">
          <div class="ab-code-bar" aria-hidden="true"><i></i><i></i><i></i></div>
          <div class="ab-code"><span class="cm">// about me</span>
<span class="kw">const</span> <span class="wh">zoohi</span> = {
  name:  <span class="st">"정주희"</span>,
  role:  <span class="st">"developer"</span>,
  goal:  <span class="st">"keep learning"</span>,
  state: <span class="st">"in progress..."</span>
<span class="wh">};</span></div>
        </div>

      </div>

      <!-- 가운데: 프로필 -->
      <div class="ab-center ab-rise d1">

        <span class="ab-hi">HELLO, I'M</span>

        <h1 class="ab-name">
          정주희
          <span class="ab-wave" aria-hidden="true">👋</span>
        </h1>

        <p class="ab-role">Developer · 개발 학습 기록</p>

        <p class="ab-intro">
          <span class="mk">&ldquo;</span>
          사용자가 겪는 불편을 끝까지 따라가<br>
          원인을 찾고 해결하는 개발자입니다.
          <span class="mk">&rdquo;</span>
        </p>

        <div class="ab-rule"></div>

      </div>

      <!-- 오른쪽: 체크리스트 -->
      <div class="ab-side ab-rise d3">

        <span class="ab-chip laptop" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
            <rect x="4" y="5" width="16" height="11" rx="2"></rect>
            <path d="M2 19.5h20"></path>
          </svg>
        </span>

        <div class="ab-check-card">

          <div class="ab-check">
            <span class="ab-tick"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg></span>
            Read docs
          </div>

          <div class="ab-check">
            <span class="ab-tick"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg></span>
            Build projects
          </div>

          <div class="ab-check">
            <span class="ab-tick"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg></span>
            Solve problems
          </div>

          <div class="ab-check">
            <span class="ab-tick"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg></span>
            Write blog
          </div>

          <div class="ab-check">
            <span class="ab-tick"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg></span>
            Grow :)
          </div>

        </div>

      </div>

    </section>


    <!-- ============ 핵심역량 3개 (근거는 프로젝트에서 직접 한 일) ============ -->

    <h2 class="ab-stack-title ab-sec-h ab-rise d4">
      <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 2l1.9 5.6L19.5 9l-4.4 3.5 1.5 5.7L12 15l-4.6 3.2 1.5-5.7L4.5 9l5.6-1.4z"></path></svg>
      핵심역량
    </h2>
    <section class="ab-traits">

      <div class="ab-trait ab-rise d4">
        <div class="ab-trait-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="4" width="16" height="16" rx="4"></rect><path d="M12 8.5v7"></path><path d="M8.5 12h7"></path></svg>
        </div>
        <h3>불편하면 직접 만들어 봐요</h3>
        <p>팀 프로젝트에서 이슈를 보기 불편해서<br>노선도로 보여 주는 IssuRO를 만들었어요.</p>
      </div>

      <div class="ab-trait ab-rise d5">
        <div class="ab-trait-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="7"></circle><path d="M20 20l-3.5-3.5"></path><path d="M8.5 11l2 2 3.5-4"></path></svg>
        </div>
        <h3>된 것 같아도 한 번 더 확인해요</h3>
        <p>잘 돌아가는 것 같아도 동시에 몰리거나<br>실패하는 경우를 테스트로 다시 확인해요.</p>
      </div>

      <div class="ab-trait ab-rise d6">
        <div class="ab-trait-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="7" y="2.5" width="10" height="19" rx="2.5"></rect><path d="M11 18h2"></path></svg>
        </div>
        <h3>직접 써 보면서 불편한 걸 찾아요</h3>
        <p>만든 걸 사용자처럼 써 보다가<br>걸리는 부분이 보이면 붙잡고 고쳐요.</p>
      </div>

    </section>


    <!-- ============ Skills ============ -->
    <section class="ab-stack-wrap ab-rise d5">
      <h2 class="ab-stack-title">
        <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <path d="M12 2l1.9 5.6L19.5 9l-4.4 3.5 1.5 5.7L12 15l-4.6 3.2 1.5-5.7L4.5 9l5.6-1.4z"></path>
        </svg>
        Skills
      </h2>
      <p class="ab-skill-lead">프로젝트를 만들면서 사용한 기술입니다.</p>
      <div class="ab-skills">
{% for g in site.data.skills %}        <div class="ab-skill-row">
          <div class="ab-skill-head"><span class="ab-skill-name">{{ g.group }}</span><span class="ab-skill-from">{{ g.from }}</span></div>
          <div class="ab-stack">{% for item in g.items %}<span class="ab-tech">{{ item }}</span>{% endfor %}</div>
        </div>
{% endfor %}      </div>
    </section>


    <!-- ============ 학력 · 교육 · 자격증 ============ -->
    <section class="ab-career ab-rise d5" aria-label="학력 · 교육 · 자격증">

      <div class="ab-card ab-cv">
        <div class="ab-card-head">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M2 9l10-5 10 5-10 5z"></path><path d="M6 11v5c2 2 10 2 12 0v-5"></path></svg>
          <h3>학력 · 교육 · 경험</h3>
        </div>
        <ul class="ab-cv-list">
          <li><span class="ab-cv-main"><b>을지대학교 의료IT학과</b><small>학사</small></span><span class="ab-cv-date">2027.02 졸업 예정</span></li>
          <li><span class="ab-cv-main"><b>원티드랩 개발 교육과정</b><small>팀 프로젝트 · 기술 블로그 작성</small></span><span class="ab-cv-date is-now">수강 중</span></li>
        </ul>
        <p class="ab-cv-sub">그 밖의 경험</p>
        <ul class="ab-cv-list">
          <li><span class="ab-cv-main"><b>올리브영 트윈시티점</b><small>매장 근무 · 고객 응대</small></span><span class="ab-cv-date">2026.01 – 2026.08</span></li>
        </ul>
      </div>

      <div class="ab-card ab-cv">
        <div class="ab-card-head">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="9" r="5"></circle><path d="M9 13.5L8 21l4-2 4 2-1-7.5"></path></svg>
          <h3>자격증</h3>
        </div>
        <ul class="ab-cv-list">
          <li><span class="ab-cv-main"><b>정보처리기사</b><small>한국산업인력공단</small></span><span class="ab-cv-date">2026.12</span></li>
          <li><span class="ab-cv-main"><b>한국사능력검정시험 3급</b><small>국사편찬위원회</small></span><span class="ab-cv-date">2026.08</span></li>
          <li><span class="ab-cv-main"><b>SQLD (SQL 개발자)</b><small>한국데이터산업진흥원</small></span><span class="ab-cv-date">2025.09</span></li>
          <li><span class="ab-cv-main"><b>GTQ 2급 (그래픽기술자격)</b><small>한국생산성본부</small></span><span class="ab-cv-date">2022.09</span></li>
        </ul>
      </div>

    </section>


    <!-- ============ 정보 카드 3개 ============ -->

    <section class="ab-grid">

      <!-- 관심 있는 분야 -->
      <div class="ab-card ab-still ab-rise d5">

        <div class="ab-card-head">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 21c0-5 2-9 8-11-1 6-4 9-8 11z"></path>
            <path d="M12 21c0-4-1-7-6-9 1 5 3 7 6 9z"></path>
            <path d="M12 21v-4"></path>
          </svg>
          <h3>관심 있는 분야</h3>
        </div>

        <div class="ab-tags">
          <span class="ab-tag">Web Frontend</span>
          <span class="ab-tag">UX/UI</span>
          <span class="ab-tag">Performance</span>
          <span class="ab-tag">Database</span>
          <span class="ab-tag">CS</span>
        </div>

        <p class="ab-note">꾸준히 경험의 폭을 넓혀가는 중이에요.</p>

      </div>

      <!-- 현재 진행 중 -->
      <div class="ab-card ab-rise d6">

        <div class="ab-card-head">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 21s7-6.2 7-11a7 7 0 1 0-14 0c0 4.8 7 11 7 11z"></path>
            <circle cx="12" cy="10" r="2.5"></circle>
          </svg>
          <h3>현재 진행 중</h3>
        </div>

        <div class="ab-steps">

          <div class="ab-step now">
            <span class="ab-step-title">부트캠프 수강</span>
            <a class="ab-step-link" href="https://jhee0209.github.io/my-blog/" target="_blank" rel="noopener">배운 내용을 정리한 공부 블로그 ↗</a>
          </div>

          <div class="ab-step">
            <span class="ab-step-title">프로젝트 경험 쌓기</span>
            <span class="ab-step-desc">직접 만들고 부딪혀보기</span>
          </div>

          <div class="ab-step">
            <span class="ab-step-title">기술 블로그 꾸준히 작성하기</span>
            <span class="ab-step-desc">배운 것을 정리하고 다시 이해하기</span>
          </div>

        </div>

      </div>

      <!-- 이 블로그에서는 -->
      <div class="ab-card ab-rise d7">

        <div class="ab-card-head">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 18h6"></path>
            <path d="M10 21h4"></path>
            <path d="M12 3a6 6 0 0 1 3.5 10.9c-.3.3-.5.7-.5 1.1H9c0-.4-.2-.8-.5-1.1A6 6 0 0 1 12 3z"></path>
          </svg>
          <h3>Tech Blog에서는&hellip;</h3>
        </div>

        <div class="ab-list">
          <div>
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg>
            프로젝트하다 막혔던 문제
          </div>
          <div>
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg>
            왜 그 방법을 골랐는지
          </div>
          <div>
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12.5l5 5L20 6.5"></path></svg>
            고친 뒤 달라진 점과 남은 숙제
          </div>
        </div>

      </div>

    </section>


    <!-- ============ 연락처 · 이력서 ============ -->
    <section class="ab-contact ab-rise d7" aria-labelledby="abContact">
      <div class="ab-ct-text">
        <h2 id="abContact">Contact</h2>
        <p>궁금한 점이 있다면 편하게 연락해 주세요.</p>
      </div>
      <div class="ab-ct-links">
        <a href="mailto:dodyo0293@gmail.com"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2.5"></rect><path d="M4 7.5l8 6 8-6"></path></svg><span><b>Email</b><small>dodyo0293@gmail.com</small></span></a>
        <a href="https://github.com/{{ site.github_username }}" target="_blank" rel="noopener">{% include icon-github.html %}<span><b>GitHub</b><small>{{ site.github_username }}</small></span></a>
        <a href="{{ '/assets/files/resume-jeong-juhee.pdf' | relative_url }}" target="_blank" rel="noopener"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7 3h7l5 5v13H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2z"></path><path d="M14 3v5h5M9 13h6M9 17h6"></path></svg><span><b>이력서</b><small>PDF로 보기</small></span></a>
      </div>
    </section>


    <!-- ============ 맨 아래 문장 ============ -->

    <div class="ab-quote ab-rise d7">
      <p>&ldquo; 오늘의 작은 배움이, 내일의 큰 성장이 되기를. 💞&rdquo;</p>
    </div>

  </div>
</div>