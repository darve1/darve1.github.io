---
title: eScan 백신 업데이트 서버 침해 사고
description: 2026년 1월 인도 백신 eScan의 업데이트 서버가 뚫려 악성 파일이 배포된 사고의 과정과 원인, 대응, 아쉬웠던 점을 정리합니다.
categories:
  - 블로그/기술문서
  - 리서치
tags:
  - incident
  - supply-chain
  - software-update
  - escan
published: true
date: 2026-12-02 01:02:14 +0900
---

## 개요

2026년 1월 인도 보안 회사 MicroWorld Technologies의 백신 eScan이 업데이트로 악성 파일을 배포하는 사고가 있었습니다. 백신은 PC에서 높은 권한으로 실행되고 사용자도 백신 업데이트는 거의 의심하지 않기 때문에, 업데이트가 오염되면 피해가 커질 수밖에 없습니다. eScan 사고가 어떻게 일어났고 회사가 어떻게 대응했는지 알아봅시다.

## 사고 개요

2026년 1월 20일 공격자가 eScan의 지역 업데이트 서버 한 곳의 설정에 무단으로 접근했습니다. 그래서 약 2시간 동안 이 서버에서는 정상 업데이트 대신 가짜 Reload.exe가 배포됐습니다. Reload.exe는 원래 eScan에 들어 있는 정상 파일인데, 같은 이름의 악성 파일로 바꿔치기된 것입니다. Kaspersky가 확인한 감염 PC는 수백 대였고 대부분 인도, 방글라데시 같은 남아시아에 있었습니다.

백신은 업데이트 서버가 주는 파일을 그대로 설치하기 때문에 서버 한 곳만 장악해도 그 서버에서 업데이트를 받는 PC 전부에 원하는 파일을 보낼 수 있습니다.

## 공격 과정

가짜 Reload.exe는 순서대로 다음을 실행합니다.

1. hosts 파일을 고쳐 eScan 업데이트 서버에 접속하지 못하게 만듭니다.
2. 예약 작업을 등록해 악성 스크립트가 매일 실행되게 합니다.
3. eScan 화면에 보이는 마지막 업데이트 날짜를 오늘 날짜로 바꿔 둡니다.
4. 공격자 서버에서 추가 코드를 받아 실행하는 프로그램을 심습니다.

1번 때문에 감염된 PC는 eScan 업데이트를 더 이상 받지 못합니다. 그래서 eScan이 문제를 고친 업데이트를 내보내도 감염된 PC에는 전달되지 않습니다.

## 근본 원인

eScan은 업데이트 서버에 무단 접근이 있었을 뿐 제품 취약점은 없었다고 밝혔습니다. 공격자가 서버에 어떻게 들어왔는지는 공개되지 않았습니다.

그런데 가짜 Reload.exe는 서명이 유효하지 않은 파일이었는데도 PC에서 그대로 실행됐습니다. 업데이트 서버도, 업데이트를 받는 PC도 파일이 진짜 eScan 파일인지 확인하지 않은 셈입니다. 저는 이 점을 이번 사고의 근본 원인으로 봅니다.

## 대응

1. 문제의 서버를 격리하고 다시 구축했습니다. 인증 정보도 모두 바꿨습니다.
2. 서버 파일이 바뀌는지 실시간으로 감시하는 기능과 업데이트가 진짜인지 자동으로 검사하는 기능을 강화했습니다.
3. 감염된 PC를 고치는 패치를 만들었습니다. 감염된 PC는 업데이트를 받을 수 없기 때문에 고객이 지원팀에 연락해서 패치를 받아 직접 실행해야 했습니다.

eScan은 사고 분석을 먼저 공개한 보안 업체 Morphisec와 사고의 심각성을 두고 공개적으로 다투기도 했습니다.

## 보완이 미흡했던 점

1. 2024년에도 북한과 연계된 것으로 보이는 조직이 eScan의 HTTP 업데이트 통신을 가로채 악성 파일을 퍼뜨린 GuptiMiner 사건이 있었습니다. eScan은 그 뒤 HTTPS와 서명 검사로 통신 구간을 막았지만 서버가 직접 뚫리는 경우까지는 대비하지 못했습니다.
2. eScan은 2020년부터 서명 없는 파일은 거부한다고 밝혔었는데, 이번에는 서명이 유효하지 않은 파일이 그대로 실행됐습니다. 왜 막지 못했는지는 아직 설명이 없습니다.
3. 감염된 PC 복구는 고객이 직접 해야 했고 침입 경로는 지금까지 공개되지 않았습니다.

## 세줄 요약

- 2026년 1월 20일 eScan의 지역 업데이트 서버가 뚫려 약 2시간 동안 가짜 Reload.exe가 배포됨.
- 악성코드가 업데이트를 막아서 감염 PC는 고객이 직접 복구해야 했음.
- 2024년 GuptiMiner 이후 통신 구간은 보강했지만 서버 자체가 뚫리는 경우는 대비하지 못했음.

## 참고 자료

1. [eScan · Security Advisory ESCAN-2026-001](https://download1.mwti.net/documents/Advisory/eScan_Security_Advisory_2026.pdf)
2. [Kaspersky · Supply chain attack on eScan antivirus](https://securelist.com/escan-supply-chain-attack/118688/)
3. [Morphisec · Critical eScan Supply Chain Compromise](https://www.morphisec.com/blog/critical-escan-threat-bulletin/)
4. [The Register · AV vendor goes to war with security shop over update server scare](https://www.theregister.com/2026/01/29/escan_morphisec_dispute/)
5. [Gen Digital · GuptiMiner: Hijacking Antivirus Updates](https://www.gendigital.com/blog/insights/research/guptiminer-hijacking-antivirus-updates-for-distributing-backdoors-and-casual-mining)
