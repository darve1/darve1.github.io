---
title: Notepad++ 업데이트 하이재킹 사고
description: 2025년 6월부터 12월까지 Notepad++의 업데이트 요청이 가로채져 일부 사용자에게 악성코드가 설치된 사고의 과정과 원인, 대응, 아쉬웠던 점을 정리합니다.
categories:
  - 블로그/기술문서
  - 리서치
tags:
  - incident
  - supply-chain
  - software-update
  - notepad++
published: true
date: 2026-12-02 01:02:07 +0900
---

## 개요

Notepad++는 Windows에서 많이 쓰는 무료 텍스트 편집기이고, 새 버전이 나오면 자동으로 받아 설치하는 업데이트 기능이 있습니다. 2026년 2월 Notepad++ 개발자는 2025년 6월부터 12월까지 이 업데이트가 공격자에게 가로채져 일부 사용자에게 악성코드가 설치됐다고 발표했습니다. 업데이트가 어떻게 가로채졌고 개발자가 어떻게 대응했는지 알아봅시다.

## 사고 개요

공격자가 뚫은 곳은 Notepad++ 웹사이트를 올려 둔 공유 호스팅 서버였습니다. 공유 호스팅은 여러 고객의 웹사이트를 서버 한 대에 함께 올려 두는 저렴한 호스팅 방식입니다. Notepad++ 프로그램 코드는 건드리지 않았습니다. 날짜순으로 정리하면 다음과 같습니다.

1. 2025년 6월에 공격자가 호스팅 서버에 침입했습니다.
2. 2025년 10월 23일에 공식 포럼에 업데이트 프로그램이 이상한 파일을 실행했다는 글이 처음 올라왔습니다.
3. 2025년 12월 2일에 공격자의 접근이 완전히 끊겼습니다.
4. 2026년 2월 2일에 Notepad++가 사고를 공식 발표했습니다.

공격자는 업데이트를 받는 사용자 중 일부만 골라서 노렸습니다. Kaspersky가 확인한 감염 PC는 베트남, 필리핀 등에 있는 약 12대였고, Rapid7은 중국과 연계된 해킹 조직 Lotus Blossom의 소행으로 봤습니다.

## 공격 과정

당시 Notepad++의 업데이트 프로그램인 GUP.exe는 순서대로 다음을 실행했습니다.

1. Notepad++ 웹사이트에 HTTPS로 접속해 새 버전이 있는지 묻습니다.
2. 서버는 설치 파일의 다운로드 주소를 답합니다.
3. GUP.exe는 그 주소에서 설치 파일을 받아 바로 실행합니다.

공격자는 장악한 호스팅을 이용해 골라 둔 사용자에게만 2번의 다운로드 주소를 자기 서버 주소로 바꿔 보냈습니다. GUP.exe는 그 주소에서 공격자의 파일을 받아 실행했고, 그 결과 PC에 Cobalt Strike나 Chrysalis 같은 백도어가 설치됐습니다.

HTTPS는 지금 진짜 notepad-plus-plus.org 서버와 통신하고 있다는 것을 보장해 줍니다. 그런데 진짜 서버를 올려 둔 호스팅이 장악됐기 때문에, 통신은 정상이지만 응답이 공격이었습니다.

## 근본 원인

직접적인 원인은 공유 호스팅 서버가 뚫린 것인데, 공격자가 어떻게 들어왔는지는 밝혀지지 않았습니다.

서버 하나가 뚫린 것만으로 사용자 PC에서 악성코드가 실행된 데는 업데이트 프로그램의 책임이 큽니다. 서버 응답에는 서명이 없었고, GUP.exe는 다운로드 주소가 어느 사이트든 그대로 따라가 받은 설치 파일을 서명 확인 없이 실행했습니다. 게다가 Notepad++의 코드 서명 인증서가 2025년 5월에 만료됐고 새 공인 인증서는 10월에야 받았기 때문에 공격 기간에는 서명 검사를 강제하기도 어려웠습니다.

저는 HTTPS로 통신 구간만 지키고 받은 응답과 파일이 진짜인지는 확인하지 않은 것을 근본 원인으로 봅니다.

## 대응

업데이트 프로그램은 다음 순서로 고쳐졌습니다.

1. 2025년 11월 v8.8.8부터 설치 파일은 GitHub 공식 저장소에서만 받도록 제한했습니다.
2. 2025년 12월 v8.8.9부터 받은 설치 파일의 서명을 확인하고 실패하면 업데이트를 멈추게 했습니다.
3. 2026년 2월 v8.9.2부터는 서버 응답에도 서명을 붙여서 응답과 설치 파일을 모두 검증합니다.

웹사이트는 다른 호스팅 업체로 옮겼고, 사용자에게는 자동 업데이트 대신 공식 사이트에서 설치 파일을 직접 받아 설치하라고 안내했습니다.

## 보완이 미흡했던 점

1. 포럼에 첫 보고가 올라온 뒤 설치 파일 서명 검증이 들어가기까지 47일, 서버 응답 서명까지는 116일이 걸렸습니다.
2. 개발자는 처음에 실제로 악용된 사례는 모른다고 답했고, 포럼 운영진은 v8.8.8을 DNS 스푸핑에 대비한 업데이트라고 소개했습니다. 실제 원인은 호스팅 침해였습니다.
3. 고친 버전도 이미 설치된 옛 GUP.exe로 받으면 검증 없이 받게 됩니다. 그래서 사용자가 공식 사이트에서 새 버전을 직접 설치해야 했습니다.

## 세줄 요약

- 2025년 6월부터 12월까지 Notepad++ 웹사이트의 공유 호스팅이 뚫려, 일부 사용자의 업데이트에 가짜 다운로드 주소가 전달됨.
- 업데이트 프로그램이 응답과 설치 파일의 진위를 확인하지 않아 백도어가 설치됨.
- 이후 응답과 설치 파일을 둘 다 서명으로 검증하게 고쳤지만, 대응이 느렸고 침입 경로는 밝혀지지 않았음.

## 참고 자료

1. [Notepad++ · Notepad++ Hijacked by State-Sponsored Hackers](https://notepad-plus-plus.org/news/hijacked-incident-info-update/)
2. [Notepad++ · v8.9.2 release: Double-Lock Update Security](https://notepad-plus-plus.org/news/v892-released/)
3. [Notepad++ Community · autoupdater and connection temp.sh](https://community.notepad-plus-plus.org/topic/27212/autoupdater-and-connection-temp-sh)
4. [Hostinger · Hostinger server unauthorized access case](https://www.hostinger.com/blog/notepad-unauthorized-access/)
5. [Kaspersky · The Notepad++ supply chain attack](https://securelist.com/notepad-supply-chain-attack/118708/)
6. [Rapid7 · The Chrysalis Backdoor](https://www.rapid7.com/blog/post/tr-chrysalis-backdoor-dive-into-lotus-blossoms-toolkit/)
