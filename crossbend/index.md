---
title: 크로스 벤드: 시티 아웃스 개인정보처리방침 / Cross Bend: City Outs Privacy Policy
---

# 크로스 벤드: 시티 아웃스 개인정보처리방침

크로스 벤드: 시티 아웃스(이하 "앱")는 따로 회원가입이 없습니다. Google 로그인은 고를 수 있고, 고르면 온라인 계정이 그 Google 계정에 이어집니다(2장). 봇(컴퓨터)과 하는 경기는 서버로 아무것도 보내지 않습니다. **온라인 대전**을 하면 게임을 위해 아래 4장의 정보가 Google Firebase 서버에 저장됩니다.

## 1. 앱이 기기 안에 저장하는 정보
- 조작·화면·소리 설정(조작 방식, 감도, 왼쪽 사격 버튼, 조준 도움, 기울기 조준, 진동, 소리 크기, 화면 품질, 지도 표시, 날씨 사용 여부), 봇전에서 고른 맵·인원·난이도, 고른 총, 과녁 연습 최고 기록, 첫 실행 안내를 봤는지, 받아 둔 날씨 예보.
- 휴대폰에 저장되고 개발자에게 보내지 않습니다. 휴대폰의 자동 백업(구글 계정 백업)을 켜 둔 경우에는 구글의 백업 기능으로 사용자의 구글 계정에 함께 백업될 수 있으며, 개발자는 그 백업을 받거나 볼 수 없습니다.
- 앱을 지우면 휴대폰 안의 정보는 지워집니다. 자동 백업을 켜 둔 경우 구글 백업에 남은 사본은 앱을 다시 설치할 때 돌아올 수 있고, 휴대폰 설정의 구글 백업에서 지울 수 있습니다.

## 2. Google 계정으로 로그인 (선택)
처음 화면이나 설정에서 "Google 계정으로 로그인"을 고르면 Google이 로그인 창을 띄웁니다. 로그인이 끝나면 앱은 Google이 준 로그인 확인값으로 온라인 계정(Google Firebase 로그인)을 그 Google 계정에 잇습니다. 그래서 다른 휴대폰에서 같은 Google 계정으로 로그인해도 같은 닉네임과 등급이 이어집니다. 이때 Google Firebase 로그인 기록에 그 Google 계정의 **이메일 주소, 이름, 프로필 사진 주소, Google 계정 번호**가 저장됩니다(Firebase가 Google 로그인을 처리하며 저장하는 값이며, 앱 화면이나 게임 서버 데이터, 다른 사용자에게는 보이지 않습니다). 계정 관리(로그인 유지, 같은 계정 찾기, 삭제 요청 처리)에만 씁니다. 로그인 확인값은 이때 한 번만 쓰고 저장하지 않습니다. 화면에 보여 주는 Google 이름은 이 휴대폰에만 저장되며, 설정의 "로그아웃"이나 앱 삭제로 지워집니다(휴대폰의 Google 백업을 켜 두었다면 본인 계정 백업에 들어갈 수 있습니다). 로그아웃해도 "이 앱에 Google 계정으로 로그인한 적이 있다"는 기록은 본인 Google 계정에 남으며, Google 계정 설정의 "서드 파티 앱 및 서비스"에서 지울 수 있습니다. 로그인하지 않고 게스트로 모든 기능을 쓸 수 있습니다. 로그인 과정은 Google 개인정보처리방침(https://policies.google.com/privacy)을 따릅니다.

## 3. 날씨 예보 받기
바깥 맵의 날씨를 그날 서울 날씨에 맞추기 위해, 앱은 노르웨이 기상청(MET Norway)의 예보 서버(`api.met.no`)에 예보를 요청합니다.
- 보내는 것: **서울의 고정된 좌표 한 곳**(위도 37.57, 경도 126.98)에 대한 예보 요청입니다. 요청 머리말에는 앱 이름과 개발자 연락처 이메일(모든 사용자에게 같은 값이며 사용자의 이메일이 아님), 그리고 앱이 지난번에 받은 예보의 수정 시각(서버가 알려 준 값, 같은 예보를 다시 받지 않기 위한 것)이 들어갑니다. 사용자의 위치, 기기 ID, 계정 정보는 보내지 않습니다. 앱은 위치 권한을 쓰지 않습니다.
- 인터넷 요청이므로 상대 서버에는 기기의 IP 주소가 보입니다. 이 정보는 MET Norway가 자기 방침(https://www.met.no/en/About-us/privacy)에 따라 처리하며 한국 밖에서 처리될 수 있습니다. 개발자는 이 정보를 받거나 보관하지 않습니다.
- 설정의 "날씨"를 "맑음 고정"으로 바꾸면 요청하지 않습니다. 인터넷이 없어도 게임은 그대로 됩니다(맑은 날씨로).

## 4. 온라인 대전
온라인 대전(빠른 매칭, 친구 방)을 하면 게임을 위해 다음 정보가 Google Firebase 서버(Google이 개발자 대신 처리하며 한국 밖에서 처리될 수 있음)에 저장됩니다.
- **온라인 계정 번호**: 앱이 자동으로 받는 무작위 번호입니다. 게스트는 이름, 전화번호, 이메일이 들어 있지 않은 익명 번호이고, Google로 로그인하면 2장처럼 그 Google 계정에 이어진 번호입니다.
- **닉네임**: 처음에 자동으로 정해지거나 직접 정한 게임 이름입니다. 같은 방 사람에게 보이며, 같은 닉네임을 두 사람이 쓰지 않도록 서버에 "이 닉네임은 이 번호가 씀" 목록으로 남습니다.
- **온라인 등급**: 등급 점수, 판 수, 이긴 수. 같은 방 사람에게 보입니다.
- **경기 정보**: 경기 중 자리, 조준, 사격, 맞은 것, 방 번호와 방 코드. 같은 방 사람에게 전해지고, 경기와 방이 끝나면 지워집니다.
- **신고 기록**: 다른 사람을 신고하면 신고한 사람의 익명 번호, 신고 당한 닉네임, 이유가 남습니다. 악용을 막기 위해 최대 90일 둔 뒤 지웁니다.

이 정보는 게임을 운영하는 데에만 쓰며 다른 회사에 팔거나 넘기지 않습니다. 모든 연결은 암호화(https)됩니다. 인터넷 연결이므로 Google 서버에는 기기의 IP 주소가 보이며, 이는 Google 방침에 따라 처리됩니다. Google 계정의 이메일 주소와 이름은 2장의 로그인 기록에만 있고, 게임 데이터나 다른 사용자에게는 보내지 않습니다.

## 5. 온라인 기록과 계정 지우기
- **앱 안에서 (바로 지워짐)**: 설정(톱니바퀴) → "계정" 탭 → "내 온라인 기록 지우기" → 확인. 서버의 닉네임, 등급, 온라인 계정(Google로 로그인했다면 그 로그인 기록의 이메일 주소와 이름 포함)이 지워지고 이 폰의 온라인 로그인 값도 지워집니다.
- **앱 없이 (앱을 지웠거나 폰을 바꿨을 때)**: kim.yw241024@gmail.com 으로 제목 "크로스 벤드 기록 삭제 요청", 내용에 쓰던 닉네임(과 대략 마지막으로 한 날)을 적어 보내 주세요. 받은 날부터 30일 안에 지우고 답장합니다.
- 경기 정보는 원래 경기가 끝나면 지워지므로 남지 않습니다. 신고 기록은 위 4장처럼 최대 90일 뒤 지워집니다. 봇전만 했다면 서버에 남은 정보가 없습니다.

## 6. 광고와 결제
이 버전에는 광고가 없고, 앱 안에서 돈을 내는 것도 없습니다.

## 7. 권한
인터넷 연결(온라인 대전과 날씨 예보용), 네트워크 상태 확인, 진동(총을 쏘거나 맞을 때, 설정에서 끌 수 있음)을 씁니다. 위치, 연락처, 사진, 카메라, 마이크 권한은 쓰지 않습니다.

## 8. 어린이
앱은 만 13세 이상을 대상으로 하며, 만 13세 미만 어린이를 대상으로 하지 않습니다.

## 9. 문의
개발자 연락처: kim.yw241024@gmail.com

시행일: 2026년 12월 8일

---

# Cross Bend: City Outs Privacy Policy

Cross Bend: City Outs ("the app", Korean name 크로스 벤드: 시티 아웃스) has no separate sign-up. Google sign-in is optional; if you use it, your online account is linked to that Google account (section 2). Matches against bots (computer players) send nothing to any server. If you play **online matches**, the information in section 4 is stored on Google Firebase servers to run the game.

1. **Stored on your device**: control, display and sound settings (control layout, sensitivity, left fire button, aim assist, tilt aiming, vibration, volume, graphics quality, map display, whether live weather is used), your last bot-match choices (map, team size, difficulty), your chosen guns, your best target-practice score, whether the first-launch note was shown, and the last weather forecast received. They are kept on your phone and are not sent to the developer. If your phone's Google backup is turned on, they may be included in that backup in your own Google account; the developer does not receive it and cannot see it. Uninstalling the app removes them from the phone; a copy in your Google backup (if on) may be restored when you reinstall and can be deleted in your phone's backup settings.
2. **Sign in with Google (optional)**: if you choose "Sign in with Google" on the first screen, Google shows its sign-in window. After sign-in the app uses the sign-in proof Google gives it to link your online account (Google Firebase Authentication) to that Google account, so the same nickname and rating follow you to another phone signed in with the same Google account. Firebase Authentication then stores that Google account's **e-mail address, name, profile photo URL and Google account ID** in its sign-in records (values Firebase keeps when it handles a Google sign-in; they are not shown in the app, in the game data, or to other players). They are used only for account management (keeping you signed in, finding the same account, handling deletion requests). The sign-in proof is used once and not kept. The Google name shown in the app is kept only on this phone and is removed by "Log out" in Settings or by uninstalling the app (if your phone's Google backup is on, it may be included in your own account's backup). Logging out does not remove the record in your Google Account that you signed in to this app; you can remove it under "Third-party apps & services" in your Google Account settings. Every feature works as a guest without signing in. The sign-in itself is handled under Google's Privacy Policy (https://policies.google.com/privacy).
3. **Weather forecast**: to match the outdoor maps to the day's weather in Seoul, the app requests a forecast from the Norwegian Meteorological Institute (MET Norway, `api.met.no`). The request asks for **one fixed point in Seoul** (latitude 37.57, longitude 126.98). Its headers carry the app's name with the developer's contact e-mail (the same for every user, not your e-mail) and the last-modified time of the forecast the app received before (a value the server gave, so the same forecast is not downloaded again). Your location, device IDs and account details are not sent, and the app does not use the location permission. As with any internet request, the receiving server sees your device's IP address; MET Norway handles it under its own policy (https://www.met.no/en/About-us/privacy) and may process it outside your country. The developer does not receive or keep it. Choosing "맑음 고정" (always clear) under "날씨" (weather) in Settings stops the request. The game works offline (with clear weather).
4. **Online matches**: when you play online (quick match or friend rooms), the following is stored on Google Firebase servers (Google processes it for the developer, possibly outside your country): an **online account ID** the app receives automatically (for guests an anonymous ID with no name, phone number or e-mail; with Google sign-in, the ID linked to that Google account as in section 2); your **nickname**, set automatically at first or chosen by you (visible to players in the same room, and kept in a "this nickname belongs to this ID" list so no two players share one); your **online rating** (rating, matches played and won; visible in the room); **match data** (position, aim, shots, hits, room number and room code), which is relayed to players in the same room and deleted when the match and room end; and **reports** (the reporter's anonymous ID, the reported nickname and the reason), kept for up to 90 days to prevent abuse. This information is used only to run the game and is never sold or handed to other companies. All connections are encrypted (https). As with any internet connection, Google's servers see your device's IP address, handled under Google's policies. Your Google e-mail address and name are only in the sign-in records of section 2; they are not sent in the game data or to other players.
5. **Deleting your online data and account**: in the app, open Settings (gear) → "계정" (Account) tab → "내 온라인 기록 지우기" (Delete my online data) → confirm; your nickname, rating and online account (including, if you signed in with Google, the e-mail address and name in its sign-in records) are deleted from the server right away and the online sign-in on this phone is cleared. Without the app (e.g. uninstalled or new phone), e-mail kim.yw241024@gmail.com with the subject "Cross Bend data deletion request" and the nickname you used (and roughly when you last played); we delete it within 30 days of receipt and reply. Match data is already deleted after each match; reports are deleted after at most 90 days. If you only played against bots, nothing is stored on the server.
6. **Ads and purchases**: this version has no ads and nothing to buy.
7. **Permissions**: internet access (for online matches and the forecast), network state, and vibration (when you fire or are hit; can be turned off). Location, contacts, photos, camera and microphone permissions are not used.
8. **Children**: the app is intended for users aged 13 and over and is not directed at children under 13.
9. **Contact**: kim.yw241024@gmail.com

Effective date: December 8, 2026
