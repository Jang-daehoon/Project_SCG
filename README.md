# Project_SCG
간단한 모바일 게임을 구현하여 계정 로그인 및 클라우드 데이터 저장 기능을 학습하기 위한 프로젝트입니다.
모바일 게임에서 사용되는 로그인 시스템 및 서버 데이터 관리 구조를 이해하기 위해
Firebase와 연동하여 기능을 구현했습니다.

📌 Project Goal
---
모바일 게임에서 사용하는 계정 로그인 시스템 구현
Firebase 기반 데이터 저장 및 불러오기
Unity와 Firebase 간 비동기 통신 구조 이해

🛠 Development Environment
---
Engine
- Unity 2022

Language
- C#

Backend
- Firebase

Authentication
- Google Sign-In

⚙ Implemented Features
---
🔐 Google Login
- Google 계정을 이용한 로그인 기능 구현
- Firebase Authentication 연동

💾 Data Save
- 사용자 데이터 Firebase Realtime Database 저장

📥 Data Load
- 로그인한 사용자 데이터를 Firebase에서 불러오기

📂 Database Structure
---
```
players (Collection)
 └ uid (Document)
     ├ gem
     ├ gold
     ├ maxStamina
     ├ playerLevel
     ├ playerNickname
     ├ playerTotalExp
     └ stamina
```
📖 Implementation Process
---
1. Firebase 프로젝트 생성
   - Firebase Console에서 프로젝트 생성
   - Unity 프로젝트와 연결
   - Firebase SDK 추가

2. Authentication 설정
   - Google Login 활성화
   - Firebase Authentication 연동

3. Database 설정
   - Firebase Cloud Firestore 생성
   - 사용자 UID 기반 데이터 구조 설계
   - 플레이어 데이터를 Document Field 형태로 저장
   - 로그인 시 UID를 기반으로 사용자 데이터 로드
