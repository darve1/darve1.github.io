---
title: GitHub 내부 저장소 유출 사고
description: 2026년 5월 VS Code 확장 Nx Console의 악성 업데이트로 GitHub 직원 PC가 감염되고 내부 저장소가 유출된 사고의 과정과 원인, 대응, 아쉬웠던 점을 정리합니다.
categories:
  - 블로그/기술문서
  - 리서치
tags:
  - incident
  - supply-chain
  - software-update
  - vscode
  - github
published: true
date: 2026-12-02 01:02:11 +0900
---

## 개요

VS Code에 설치한 확장 프로그램은 기본 설정에서 새 버전이 나오면 자동으로 업데이트됩니다. 2026년 5월 이 자동 업데이트로 깔린 악성 확장 때문에 GitHub 내부 저장소 약 3,800개가 유출되는 사고가 있었습니다. 악성 확장이 어떻게 만들어졌고 GitHub까지 어떻게 이어졌는지 알아봅시다.

## 사고 개요

이 사고는 다른 곳에서 시작된 공격이 몇 단계를 거쳐 GitHub까지 이어진 경우입니다. 날짜순으로 정리하면 다음과 같습니다.

1. 2026년 5월 11일에 Nx 프로젝트 기여자가 자바스크립트 패키지 TanStack의 악성 버전을 설치하면서 GitHub 토큰을 도둑맞았습니다.
2. 5월 18일에 공격자가 그 토큰으로 VS Code 확장 Nx Console의 악성 버전을 공식 마켓에 올렸습니다. 악성 버전은 약 18분 뒤에 내려졌습니다.
3. 그 사이에 GitHub 직원 PC에 악성 버전이 자동 업데이트로 깔렸습니다.
4. 5월 20일에 GitHub가 내부 저장소 유출을 발표했습니다.

GitHub는 유출된 것은 내부 저장소뿐이며 고객 데이터가 피해를 입었다는 증거는 없다고 밝혔습니다. 자기들이 했다고 주장한 TeamPCP는 2026년 3월 보안 스캐너 Trivy를 오염시킨 공격에도 이름이 오른 그룹입니다.

## 공격 과정

악성 Nx Console은 순서대로 다음을 실행했습니다.

1. 사용자가 VS Code에서 작업 폴더를 열면 터미널에 보이지 않는 백그라운드 작업을 띄웁니다.
2. 백그라운드 작업이 Nx 공식 저장소에 숨겨 둔 코드를 받아 실행합니다.
3. 받아 온 코드가 GitHub 토큰, 클라우드 자격 증명, SSH 키 등을 모아 외부로 보냅니다.

사용자는 원래 쓰던 확장이 업데이트됐을 뿐이라 알아채기 어려웠습니다. GitHub는 공격자가 어떤 토큰으로 저장소를 가져갔는지 밝히지 않았는데, 3번에서 모은 직원의 GitHub 토큰을 썼을 가능성이 높아 보입니다.

## 근본 원인

Nx는 사후 분석에서 다음 원인을 꼽았습니다.

1. 개발자 PC에 저장된 GitHub 토큰을 아무 프로그램이나 꺼낼 수 있었습니다.
2. Nx Console은 한 사람의 승인만으로 새 버전을 배포할 수 있었습니다.

VS Code에서 확장은 사용자와 같은 권한으로 실행되고 자동 업데이트도 기본으로 켜져 있습니다. 그래서 게시자 계정 하나만 뚫려도 그 확장을 쓰는 PC에 악성 코드가 바로 깔립니다. 저는 개발자 한 명의 토큰만 있으면 배포가 되고 그 배포가 확인 없이 사용자 PC에 깔리는 구조가 근본 원인이라고 봅니다.

## 대응

1. GitHub는 직원 기기를 격리하고 중요한 비밀값을 바꿨습니다. 예방 차원에서 GitHub Enterprise Server의 서명 키도 바꿨습니다.
2. Nx는 새 버전을 낼 때 관리자 두 명이 승인해야 하도록 바꿨고, 개발 PC에서 GitHub CLI를 직접 쓰지 못하게 했습니다.
3. 2026년 6월에 나온 VS Code 1.123부터는 새 버전이 공개되고 2시간이 지나야 확장이 자동 업데이트됩니다.

## 보완이 미흡했던 점

1. 2025년 10월에 보안 업체 Wiz가 확장 게시자의 토큰만 있으면 많은 PC에 악성 코드를 보낼 수 있다고 경고한 적이 있습니다. 하지만 그때 나온 대책은 토큰이 실수로 공개되는 경우만 다뤘고, PC에서 토큰을 훔쳐 가는 경우는 막지 못했습니다.
2. 새 버전이 올라오면 바로 설치됐기 때문에 18분 만에 내렸는데도 피해가 생겼습니다. 2시간을 기다리게 하는 설정은 사고가 난 뒤인 6월에야 들어왔습니다.
3. 직원 한 명의 PC로 어떻게 내부 저장소 수천 개에 접근할 수 있었는지는 아직 공개되지 않았습니다. GitHub가 내겠다고 한 상세 보고서도 12월 현재까지 나오지 않았습니다.

## 세줄 요약

- 2026년 5월 TanStack 패키지 오염으로 Nx 기여자의 토큰이 털렸고, 공격자는 이 토큰으로 Nx Console 확장의 악성 버전을 올림.
- 자동 업데이트로 악성 버전이 GitHub 직원 PC에 깔렸고, 내부 저장소 약 3,800개가 유출됨.
- 확장이 사용자 권한으로 돌고 게시 즉시 자동 설치되는 구조와 한 사람 승인 배포가 문제였음.

## 참고 자료

1. [GitHub · Investigating unauthorized access to GitHub's internal repositories](https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/)
2. [Nx · Postmortem: Nx Console v18.95.0 supply-chain compromise](https://nx.dev/blog/nx-console-v18-95-0-postmortem)
3. [Microsoft · Extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security)
4. [Microsoft · VS Code 1.123 릴리스 노트](https://code.visualstudio.com/updates/v1_123)
5. [Wiz · Supply chain risk in VSCode extension marketplaces](https://www.wiz.io/blog/supply-chain-risk-in-vscode-extension-marketplaces)
