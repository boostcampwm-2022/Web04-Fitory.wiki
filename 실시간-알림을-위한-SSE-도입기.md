> 작성자: 이진재

# Situation

Fitory는 여타 SNS 서비스들처럼 알림 기능을 제공한다.

누군가 나를 팔로우 했을때, 내가 팔로우하는 사람이 운동을 완료했을때 나에게 알림이 온다.

카카오톡, 페이스북처럼 사용자가 아무 상호작용을 하지 않아도 실시간으로 안 읽은 알림을 보여주도록 구현하고 싶었다.

<img width="64" alt="스크린샷 2022-12-14 오후 1 39 36" src="https://user-images.githubusercontent.com/79911816/207507317-774465f2-695a-474f-9df1-bc419f931179.png">
<img width="60" alt="image" src="https://user-images.githubusercontent.com/79911816/207507398-3f3a7abc-9314-4632-8630-042b0b39850a.png">

# Try 1

### How

가장 무식한 방법으로, 1초마다 클라이언트에서 서버로 안 읽은 알림 개수를 응답하는 API를 요청할 수 있겠다.

하지만 이는 클라이언트와 서버와의 Connect & Disconnect 비용 문제로 인해 실행할 수 없는 방법이었고, 

여기서 Server Sent Event (SSE) 라는 개념이 등장한다.

<img width="525" alt="스크린샷 2022-12-14 오후 1 56 56" src="https://user-images.githubusercontent.com/79911816/207509536-173dfc10-e55f-4ea6-896e-04c5cd5b439c.png">

<img width="500" alt="스크린샷 2022-12-14 오후 1 57 17" src="https://user-images.githubusercontent.com/79911816/207509580-ddc17702-91f4-41ad-9583-2d710f30c929.png">

기존의 Http 통신은 요청 & 응답 후 Connect를 끊어버리는 Stateless한 방식이지만,

SSE는 Connect를 계속 유지한 채로 특정 조건에 따라 클라이언트에게 단방향으로 요청을 보낼 수 있는 방식이다.

### Effect

클라이언트가 최초 1회 Connect 한 후, 

필요할때마다 서버가 응답을 내려주는 프로세스를 구현할 수 있다.

### Problem

# Try 2

### How

NestJS 공식 문서를 따라 1초마다 DB에 안 읽은 알림 개수를 가져오는 쿼리를 날려

각 클라이언트에게 응답하는 방식으로 구현했다.

### Effect



### Problem

하지만 1초마다 DB에 접근하는 것 또한 Connect & Disconnect 비용이 상당한데,

N명의 사용자가 있으면 M초 동안 N * M번의 요청이 DB에 전해지기 때문이다.

### Better Idea

그래서 알림 갱신이 필요한 사용자의 pk를 서버 전역 객체에 저장해두고,

# Try 3

### How

각 클라이언트는 1초마다 DB가 아닌 서버 전역 객체를 조회하여

변동 사항이 있을때만 `sing: true` 를 응답하는 식으로 구현했다.

### Effect

pk가 777번인 사용자를 1, 2, 3, 4번 사용자 총 4명이 팔로우하고 있다 가정하자.

777번 사용자가 운동을 완료하면 팔로워들에게 알림이 가게 되는데,

Set<number> 타입의 서버 전역 객체에 777번 사용자의 팔로워들의 pk인 1, 2, 3, 4를 add 후

각 사용자들은 1초마다 서버 전역 객체를 참조하고있기 때문에 실시간으로 자신에게 알림이 왔음을 인지할 수 있게 된다.

### Problem

