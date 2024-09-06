### 데이터베이스 구조

테이블 | 이름 | 타입 | 비고 | 데이터 예시 | 설명
-- | -- | -- | -- | -- | --
users | userId | string | 유저 아이디 |   |  
  | displayName | string | 유저 닉네임 | 고낙연의오른팔 |  
  | email | string | 이메일 | gonakRA@gmail.com |  
  | photoURL | string | 프로필 이미지 URL |   |  
  | bio | string | 자기 소개글 | 안녕하세요, 조장낙연의 오른팔 김다은입니다. |  
  | subscriptions | string[ ] | 구독한 플레이리스트 목록 |   | 구독한 플레이 리스트 아이디가 저장됨
  | followers | string [ ] | 내가 팔로우하는 사람 목록 |   | 팔로우한 사람들의 유저 아이디가 저장됨
  | following | string [ ] | 나를 팔로잉하는 사람 목록 |   | 팔로잉하는 사람들의 유저 아이디가 저장됨
  |   |   |   |   |  
posts | postId | string | 포스트 아이디 |   |  
  | userId | string | 유저 아이디 |   | 포스트를 작성한 사람의 유저 아이디가 저장됨
  | playlistId | string | 플레이리스트 아이디 |   | 포스트 안의 영상이 포함된 플레이리스트 아이디가 저장됨
  | content | string | 포스트 컨텐츠(영상 제외) | 00:00 NewJeans is loyal 🩷01:54 NewJeans had a talk 🤍15:17 NewJeans played Balance game 💛20:38 NewJeans played a game 💚 | 포스트 작성자가 영상과 관련하여 언급한 내용들이 저장됨
  | createdAt | datetime | 포스트 작성된 시간 | 2024-08-22 12:16:55 |  
  | likes | string [ ] | 포스트에 좋아요 누른 사람들의 유저 아이디 목록 |   |  
  | comments | object | 포스트에 대한 댓글 관련된 서브 컬렉션 |   | 댓글 정보가 저장된 서브 컬렉션
  | video | object | 포스트에 포함된 영상 |   | 영상 정보가 저장된 서브 컬렉션
  |   |   |   |   |  
playlists | playlistId | string | 플레이 리스트 아이디 |   |  
  | userId | string | 유저 아이디 |   | 플레이 리스트를 만든 사람의 유저 아이디가 저장됨
  | title | string | 플레이 리스트 제목 | 작업할 때 듣기 좋은 음악 |  
  | createdAt | datetime | 플레이리스트가 생성된 시각 | 2024-08-22 12:36:55 |  
  | isPublic | boolean | 플레이리스트 공개 여부 | true |  
  | videos | object [ ] | 플레이리스트에 포함되는 영상 목록 |   | 영상 정보가 저장된 서브 컬렉션
  |   |   |   |   |  
notifications | notificationId | string | 알림 아이디 |   |  
  | userId | string | 유저 아이디 |   | 알림이 온 사람의 유저 아이디
  | type | string | 알림 유형 | 구독, 팔로우, .. |  
  | relatedUserId | string | 유저 아이디 |   | 알림과 관련 있는 사람의 유저 아이디
  | createdAt | datetime | 알림이 온 시간 | 2024-08-22 12:56:55 |  
  | isRead | boolean | 알림 확인 여부 | false |  
  |   |   |   |   |  
videos | videoId | string | 비디오 아이디 |   |  
  | videoUrl | string | 영상 URL |   |  
  | thumbnailUrl | strng | 영상 썸네일 |   |  
  |   |   |   |   |  
replies | replyId | string |   |   |  
  | commentId | string |   |   |  
  | content | string |   |   |  
  | createdAt | datetime |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
comments | commentId | string | 댓글 아이디 |   |  
  | userId | string | 유저 아이디 |   | 댓글을 작성한 사람의 유저 아이디가 저장됨
  | content | string | 댓글 내용 | 뉴진스 너무 이쁘당 |  
  | createdAt | datetime | 댓글이 작성된 시각 |   |  
  | likes | string [ ] | 댓글에 좋아요 누른 사람 목록 |   |  
  | comments | object [ ] | 대댓글 목록 |   |  

