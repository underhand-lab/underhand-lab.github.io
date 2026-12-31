---
marp: true
theme: project
paginate: true
title: Sit-Val
date: 2026-01-01
tags: [sit-val, 도구, 야구]
---

<!-- _class: project-browser -->

![SIT-Val 주자·아웃별 기대 득점 표](sit-val-screen.png)

###### Situation-based Value model

## ![](../icons/ball.svg) 상황으로 읽는 타격

타격 결과를 주자, 아웃, 득점 상황으로
해석하고, 각 결과가 만드는 기대 득점의
변화를 계산합니다.

---

<!-- _class: project-browser -->

![SIT-Val 상황별 득점 확률 화면](sit-val-prob.png)

###### 계산 모델

## ![](../icons/diamond.svg) 24개의 상황

- 주자 8가지 × 아웃 3가지
- 흡수 마르코프 연쇄로 기대 득점 계산
- 도루, 폭투, 추가 진루, 병살 반영
- 선수별 주루 능력 설정

---

<!-- _class: project-browser -->

![SIT-Val 리그 득점 환경 화면](sit-val-value.png)

###### 리그

## ![](../icons/pennant.svg) 득점 환경

- RE24
- n점 이상 득점 확률
- 타구 결과별 가치
- 선수의 개인 가치

---

###### 선수

## ![](../icons/bat.svg) 타자의 가치

- 기본 통계와 확장 타격 지표
- 가중 출루율(wOBA)
- 득점 창출력(wRC+)
- 평균 대비 득점 기여(wRAA)

---

###### 라인업

## ![](../icons/lineup.svg) 타순 실험

- 9이닝당 기대 득점과 타순별 RE24
- 선두타자가 될 확률과 횟수
- 득점 확률
- 모든 타순에서 최적·최악 타순 탐색

---

###### 데이터

## ![](../icons/glove.svg) 기록 넣기

- 양식을 받아 CSV로 선수와 라인업 입력
- 로그인하면 내 리그, 팀, 선수, 라인업 관리
- 공개와 비공개 선택
- 통합 검색

---

###### 구조

## ![](../icons/glove.svg) 만든 방법

- React, TypeScript, Vite, Supabase
- 계산 엔진을 sit-val-core 패키지로 분리
- 계산은 Web Worker에서 실행
- 기준값과 비교하는 회귀 테스트
- AI 도구(Gemini, Claude)를 활용해 개발

---

###### sit-val-core v0.1.1

## ![](../icons/pennant.svg) 써 보기

설치 없이 브라우저에서 바로 씁니다.

[Web](https://underhand-lab.github.io/sit-val/) [계산 엔진](https://github.com/underhand-lab/sit-val/tree/main/@packages/sit-val-core)
