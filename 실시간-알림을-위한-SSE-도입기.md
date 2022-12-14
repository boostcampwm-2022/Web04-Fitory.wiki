> 작성자: 이진재

# Situation

Fitory는 여타 SNS 서비스들처럼 알림 기능을 제공한다.

누군가 나를 팔로우 했을때, 내가 팔로우하는 사람이 운동을 완료했을때 나에게 알림이 온다.

카카오톡, 페이스북처럼 사용자가 아무 상호작용을 하지 않아도 실시간으로 안 읽은 알림을 보여주도록 구현하고 싶었다.

<img width="64" alt="스크린샷 2022-12-14 오후 1 39 36" src="https://user-images.githubusercontent.com/79911816/207507317-774465f2-695a-474f-9df1-bc419f931179.png">
<img width="60" alt="image" src="https://user-images.githubusercontent.com/79911816/207507398-3f3a7abc-9314-4632-8630-042b0b39850a.png">

# SSE

가장 무식한 방법으로, 1초마다 클라이언트가 서버에게 안 읽은 알림 개수를 응답하는 API를 요청할 수 있겠다.

하지만 이는 Connect & Disconnect 비용 문제로 인해 실행할 수 없는 방법이었고, 

여기서 Server Sent Event (SSE) 라는 개념이 등장한다.

<img width="525" alt="스크린샷 2022-12-14 오후 1 56 56" src="https://user-images.githubusercontent.com/79911816/207509536-173dfc10-e55f-4ea6-896e-04c5cd5b439c.png">

<img width="500" alt="스크린샷 2022-12-14 오후 1 57 17" src="https://user-images.githubusercontent.com/79911816/207509580-ddc17702-91f4-41ad-9583-2d710f30c929.png">

기존의 Http 통신은 요청 & 응답 후 Connect를 끊어버리는 Stateless한 방식이지만,

SSE는 Connect를 계속 유지한 채로 특정 조건에 따라 클라이언트에게 단방향으로 요청을 보낼 수 있는 방식이다.

# Try 1 - Interval to DB

### How

NestJS 공식 문서를 따라 1초마다 DB에 안 읽은 알림 개수를 가져오는 쿼리를 날려

각 클라이언트에게 응답하는 방식으로 구현했다.

### Effect

클라이언트가 최초 1회 Connect 한 후, 

필요할때마다 서버가 응답을 내려주는 프로세스를 구현할 수 있다.

### Problem

1초마다 DB에 접근하는 것 또한 Connect & Disconnect 비용이 상당한데,

N명의 사용자가 있으면 M초 동안 N * M번의 요청이 DB에 전해지기 때문이다.

### Better Idea

DB 접근이 부담스럽다면 DB 대신 서버에 전역 객체를 두면 어떨까?

# Try 2 - Interval to Global Object

### How

`Set<number>` 타입의 `alarmBar` 라는 이름의 서버 전역 객체를 선언한다.

알림 갱신이 필요한 사용자의 pk가 `alarmBar`에 add 되게 된다.

`alarmBar`에 사용자의 pk가 없다면 알림 갱신이 필요하지 않다는 의미이다.

각 사용자는 1초마다 `alarmBar`에 자신의 사용자 pk가 있는지 조회하고,

있을때만 `sign: true`를 응답 받고 그제서야 DB에 안 읽은 알림 개수를 조회하는 API를 날려 실시간성을 보장받는다.

### Effect

DB 보다는 전역 객체의 접근 비용이 저렴하다.

또한 실시간성도 보장된다.

### Problem

setInterval 방식으로 1초마다 조회하는 polling 방식은 프로세스에 부담이 되므로,

차라리 socket을 사용하는 게 나을 수도 있다는 멘토님의 조언을 받았다.

서버에 저장된 객체를 매개하여 통신하기 때문에 서버가 다운되면 데이터가 휘발된다는 단점이 있다.

### Better Idea

알림 이벤트가 어디선가 일어날때만 emit하는 방식을 위해 EventEmitter를 사용해보면 어떨까?

# Try 3 - Event Emitter

### How

클라이언트는 최초 1회 앱 접속시 SSE Connect를 위해 1회 요청을 한다.

이때 사용자 pk를 같이 전송해 EventEmitter에 `사용자pk.ch` 이름으로 이벤트를 등록한다.

EventEmitter는 복수개의 Service에서 접근되므로 Singleton으로 구현되어야 한다.

누군가 운동을 완료하면, 그 팔로워들의 pk를 가져와서

`팔로워pk.ch` 이름의 이벤트를 emit하면 SSE Connect시 연결된 pipe를 통해

각 팔로워들이 실시간으로 알림을 받을 수 있게 된다.

### Effect

DB, 서버 전역 객체의 접근 없이 동작이 가능하다.

polling 방식이 아니라서 프로세스의 부담이 없음에도 불구하고 실시간성이 보장된다.

