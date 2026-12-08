# 프론트 엔드

## 개발 기록

SSAFY 첫 프로젝트 A-tension 화상 수업 서비스 화면 기록.

### 화상 수업 화면
수업 화면에서 참여자 영상, 채팅, 하단 툴바(음소거, 비디오, 게임, 화면공유, 이모지, 익명질문 등)를 확인했다.

![화상 수업 화면](docs/screenshots/01-class-video-chat.webp)

이모지 아이템을 사용하면 참여자 영상 위에 이모지가 표시된다.

![이모지 반응](docs/screenshots/02-class-emoji-reaction.webp)

### 랜덤 아이템 뽑기 API 응답
`Draw.tsx`에서 랜덤 아이템 생성 API를 호출해 이모지 아이템을 받아온 응답.

![랜덤 아이템 API 응답](docs/screenshots/03-random-item-api-response.png)

### OpenVidu 연결 테스트
OpenVidu로 두 공간을 연결해 영상 송수신을 테스트한 화면.

![OpenVidu 테스트 1](docs/screenshots/04-openvidu-test-1.webp)
![OpenVidu 테스트 2](docs/screenshots/05-openvidu-test-2.webp)
![OpenVidu 테스트 3](docs/screenshots/06-openvidu-test-3.webp)
