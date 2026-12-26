---
title: "ash-update 개인정보처리방침"
permalink: /ash-update/privacy/ko/
layout: doc
author_profile: false
toc: true
product: ash-update
lang: ko
alt_lang: /ash-update/privacy/
alt_lang_label: "English"
effective_date: "2026-12-02"
updated: "2026-12-02"
---

{% include doc-meta.html %}

개발자: 안수한 — glorygem195@gmail.com

## 1. ash-update 란

ash-update 는 개발자가 자기 PC 에서 실행해 자기 앱을 스토어에 올리고 자기 AdMob 설정을 관리하는 명령줄
도구입니다. ash-update 서버는 없으며, 도구가 개발자의 PC 에서 Google API 로 직접 통신합니다.

## 2. 접근하는 Google 사용자 데이터

AdMob 기능을 위해 개발자가 로그인할 때에만 아래 Google OAuth 권한을 요청합니다.

| 권한 | 사용 목적 |
|---|---|
| `https://www.googleapis.com/auth/admob.readonly` | 개발자의 AdMob 앱·광고 단위 목록을 읽어, 앱 프로젝트에 들어간 ID 가 맞는지 확인 |
| `https://www.googleapis.com/auth/admob.monetization` | 요청할 때 개발자 본인 계정에 AdMob 앱·광고 단위를 만듦 |

읽는 데이터는 AdMob 앱·광고 단위의 이름, ID, 플랫폼, 형식뿐입니다. 수익 보고서, 지급 정보 등 그 밖의 Google
계정 데이터는 읽지 않습니다.

## 3. 이용·보관·제공

- 데이터는 개발자가 실행한 명령을 수행하고, 광고 단위 ID 를 개발자 본인의 프로젝트 파일에 적는 데에만 씁니다.
- OAuth 리프레시 토큰은 개발자의 PC(`~/.ash-update/admob.json`)에만 저장되며, Google 의 OAuth 주소 외에는
  어디로도 보내지 않습니다.
- ash-update 개발자나 제3자에게 아무것도 전송하지 않습니다. 통계, 광고, 추적이 없습니다.
- Google API 로 받은 정보의 이용과 이전은 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)
  (제한적 사용 요건 포함)을 따릅니다.

## 4. 보유와 삭제

토큰은 개발자가 `~/.ash-update/admob.json` 을 지울 때까지 PC 에 남습니다.
[myaccount.google.com/permissions](https://myaccount.google.com/permissions) 에서 언제든 접근 권한을 철회할 수 있습니다.

## 5. 변경

방침이 바뀌면 상단 시행일을 갱신하고 이 페이지에 변경 내용을 알립니다.

## 6. 문의

안수한 — [glorygem195@gmail.com](mailto:glorygem195@gmail.com)
