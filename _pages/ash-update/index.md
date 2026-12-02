---
title: "ash-update"
permalink: /ash-update/
layout: single
author_profile: false
---

개발자가 자기 앱의 새 버전을 스토어에 올리고 심사 신청까지 한 번에 끝내는 **명령줄 도구**입니다.
필요하면 AdMob 의 앱·광고 단위 설정을 확인하고, 광고 ID 를 앱 프로젝트 파일에 반영합니다.
개발자 본인의 PC 에서만 실행되며, 별도의 서버가 없습니다.

## 하는 일

- Chrome 웹 스토어: 확장 패키지 업로드, 심사 신청, 상태 조회
- AdMob(선택): 로그인한 계정의 앱·광고 단위 조회와 생성, 광고 단위 ID 를 프로젝트 파일에 기록
- Android·iOS·Windows 스토어 지원 예정

## Google 계정 접근

AdMob 기능을 쓸 때만 Google 로그인을 요청합니다. 요청하는 권한은 AdMob 데이터 보기(`admob.readonly`)와
AdMob 수익 창출 설정의 조회·생성(`admob.monetization`) 두 가지이며, 로그인한 개발자 본인의 AdMob 계정을
관리하는 데에만 씁니다. 자세한 내용은 개인정보처리방침을 보세요.

## 문서

- [개인정보처리방침 (English)](/ash-update/privacy/) · [한국어](/ash-update/privacy/ko/)
- 문의: glorygem195@gmail.com
