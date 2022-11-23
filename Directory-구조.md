> 새 Directory가 필요할 경우 팀에 공유한 뒤 추가하시면 됩니다.

# 🌕 FrontEnd

```
📦client
┣ 📂.storybook         // 스토리북 전역 설정 파일
┣ 📂cypress
┃ ┣ 📂fixtures         // mock API json
┃ ┣ 📂intergration     // cypress 테스트 코드 ❗️파일 이름은 'mypage.spec.ts'와 같은 형식으로 한다.
┃ ┣ 📂pulgins          // cypress 플러그인
┃ ┣ 📂support          // cypress 커스텀 함수
┣ 📂public
┃ ┣ 📂icons            // 아이콘 파일 
┃ ┣ 📂images           // 이미지 파일
┃ ┣ 📂fonts            // 글꼴 파일
┣ 📂src                
┃ ┣ 📂components       // 페이지 하위 컴포넌트 (* 아래 components Rule 참조)
┃ ┃ ┣ 📂design         // 디자인 시스템 컴포넌트 (ex. Modal, DropDown)
┃ ┣ 📂constants
┃ ┃ ┣ 📜consts.ts      // `const` 키워드 정의 상수
┃ ┃ ┣ 📜enums.ts       // `enum` 키워드 정의 상수
┃ ┣ 📂hoc              // 고차 컴포넌트 (ex. Context)
┃ ┣ 📂hooks            // 커스텀 훅 ❗️상태에 영향을 받는 중복되는 로직을 커스텀 훅으로 분리한다. 파일 이름은 'use...'로 시작한다.
┃ ┣ 📂pages            // 페이지 루트 컴포넌트 ❗️파일 이름은 '...Page'로 끝난다.
┃ ┣ 📂services         // 외부 API 인터페이스 ❗️파일 이름은 '...API'로 끝난다.
┃ ┣ 📂stores           // zusthand store ❗️파일 이름은 '...Store'로 끝난다.
┃ ┣ 📂stories          // 스토리북 파일 ❗️ 파일 이름은 'Button.stories.tsx'와 같은 형식으로 한다.
┃ ┣ 📂styles           // 공통으로 사용되는 스타일 (ex. 전역 스타일, theme 스타일)
┃ ┣ 📂types            // 재사용되는 타입 (ex. DTO) ❗️파일 이름은 'user.d.ts'와 같은 형식으로 한다.
┃ ┣ 📂utils            // 유틸 함수 ❗️상태에 영향을 받지 않는 로직은 유틸 함수로 분리한다. 즉, “동일한 입력"에 대해서는 “동일한 출력”을 내는 순수 함수를 말한다.
┃ ┃ ┣ 📂test           // jest 테스트 코드 ❗️파일 이름은 'getCurrentTime.spec.ts'와 같은 형식으로 한다.
┃ ┣ 📜App.tsx          // 페이지 라우팅 컴포넌트
┃ ┣ 📜index.tsx        // 렌더링 파일
┣ 📜.eslintrc.js       // eslint 설정 파일
┣ 📜cypress.json       // cypress 설정 파일    
┣ 📜tsconfig.json      // 타입스크립트 설정 파일
┣ 📜webpack.common.js  // 공통 웹팩 설정 파일
┣ 📜webpack.dev.js     // 개발 모드 웹팩 설정 파일
┣ 📜webpack.prod.js    // 배포 모드 웹팩 설정 파일
```


### `📂components` Rule

```
📂components
┣ 📂design
┃ ┣ 📂Modal
┃ ┣ 📜index.tsx         // 함수 컴포넌트
┃ ┣ 📜style.ts          // styled-components
┣ 📂Profile
┃ ┣ 📜index.tsx         
┃ ┣ 📜style.ts         
┣ 📂Calendar
┃ ┣ 📜index.tsx        
┃ ┣ 📜style.ts       
  .
  .
  .
```

- 예기치 못하게 특정 컴포넌트를 재사용할 수 있으므로 Directory를 flat하게 관리한다.
- `styled-components` 스타일 로직을 분리한다. (아래 예시 코드 참고)

```js
import * as s from './style';

...

return <s.Title />
```

<br />

# 🌑 BackEnd

> 참고해보면 좋을 소스 : [nestjs-realworld-example-app](https://github.com/lujakob/nestjs-realworld-example-app)

```
server
├── README.md
├── dist
│   ├── alarms
│   │   ├── alarms.controller.d.ts
│   │   ├── alarms.controller.d.ts.map
│   │   ├── alarms.controller.js
│   │   ├── alarms.controller.js.map
│   │   ├── alarms.module.d.ts
│   │   ├── alarms.module.d.ts.map
│   │   ├── alarms.module.js
│   │   ├── alarms.module.js.map
│   │   ├── alarms.service.d.ts
│   │   ├── alarms.service.d.ts.map
│   │   ├── alarms.service.js
│   │   ├── alarms.service.js.map
│   │   └── entities
│   │       ├── alram.entity.d.ts
│   │       ├── alram.entity.d.ts.map
│   │       ├── alram.entity.js
│   │       └── alram.entity.js.map
│   ├── app.controller.d.ts
│   ├── app.controller.d.ts.map
│   ├── app.controller.js
│   ├── app.controller.js.map
│   ├── app.module.d.ts
│   ├── app.module.d.ts.map
│   ├── app.module.js
│   ├── app.module.js.map
│   ├── app.service.d.ts
│   ├── app.service.d.ts.map
│   ├── app.service.js
│   ├── app.service.js.map
│   ├── config
│   │   ├── typeorm.config.d.ts
│   │   ├── typeorm.config.d.ts.map
│   │   ├── typeorm.config.js
│   │   └── typeorm.config.js.map
│   ├── exception
│   │   ├── HttpError.d.ts
│   │   ├── HttpError.d.ts.map
│   │   ├── HttpError.js
│   │   ├── HttpError.js.map
│   │   ├── HttpExceptionFilter.d.ts
│   │   ├── HttpExceptionFilter.d.ts.map
│   │   ├── HttpExceptionFilter.js
│   │   └── HttpExceptionFilter.js.map
│   ├── exercises
│   │   ├── dto
│   │   │   ├── every-date.dto.d.ts
│   │   │   ├── every-date.dto.d.ts.map
│   │   │   ├── every-date.dto.js
│   │   │   ├── every-date.dto.js.map
│   │   │   ├── history-of-month.dto.d.ts
│   │   │   ├── history-of-month.dto.d.ts.map
│   │   │   ├── history-of-month.dto.js
│   │   │   └── history-of-month.dto.js.map
│   │   ├── entities
│   │   │   ├── exercise.entity.d.ts
│   │   │   ├── exercise.entity.d.ts.map
│   │   │   ├── exercise.entity.js
│   │   │   └── exercise.entity.js.map
│   │   ├── exercises.controller.d.ts
│   │   ├── exercises.controller.d.ts.map
│   │   ├── exercises.controller.js
│   │   ├── exercises.controller.js.map
│   │   ├── exercises.module.d.ts
│   │   ├── exercises.module.d.ts.map
│   │   ├── exercises.module.js
│   │   ├── exercises.module.js.map
│   │   ├── exercises.service.d.ts
│   │   ├── exercises.service.d.ts.map
│   │   ├── exercises.service.js
│   │   └── exercises.service.js.map
│   ├── follows
│   │   ├── entities
│   │   │   ├── follow.entity.d.ts
│   │   │   ├── follow.entity.d.ts.map
│   │   │   ├── follow.entity.js
│   │   │   └── follow.entity.js.map
│   │   ├── follows.controller.d.ts
│   │   ├── follows.controller.d.ts.map
│   │   ├── follows.controller.js
│   │   ├── follows.controller.js.map
│   │   ├── follows.module.d.ts
│   │   ├── follows.module.d.ts.map
│   │   ├── follows.module.js
│   │   ├── follows.module.js.map
│   │   ├── follows.service.d.ts
│   │   ├── follows.service.d.ts.map
│   │   ├── follows.service.js
│   │   └── follows.service.js.map
│   ├── main.d.ts
│   ├── main.d.ts.map
│   ├── main.js
│   ├── main.js.map
│   ├── oauth
│   │   ├── google-oauth
│   │   │   ├── dto
│   │   │   │   ├── create-google-oauth.dto.d.ts
│   │   │   │   ├── create-google-oauth.dto.d.ts.map
│   │   │   │   ├── create-google-oauth.dto.js
│   │   │   │   ├── create-google-oauth.dto.js.map
│   │   │   │   ├── google-user.dto.d.ts
│   │   │   │   ├── google-user.dto.d.ts.map
│   │   │   │   ├── google-user.dto.js
│   │   │   │   ├── google-user.dto.js.map
│   │   │   │   ├── request.dto.d.ts
│   │   │   │   ├── request.dto.d.ts.map
│   │   │   │   ├── request.dto.js
│   │   │   │   ├── request.dto.js.map
│   │   │   │   ├── update-google-oauth.dto.d.ts
│   │   │   │   ├── update-google-oauth.dto.d.ts.map
│   │   │   │   ├── update-google-oauth.dto.js
│   │   │   │   └── update-google-oauth.dto.js.map
│   │   │   ├── google-oauth.controller.d.ts
│   │   │   ├── google-oauth.controller.d.ts.map
│   │   │   ├── google-oauth.controller.js
│   │   │   ├── google-oauth.controller.js.map
│   │   │   ├── google-oauth.module.d.ts
│   │   │   ├── google-oauth.module.d.ts.map
│   │   │   ├── google-oauth.module.js
│   │   │   ├── google-oauth.module.js.map
│   │   │   ├── google-oauth.service.d.ts
│   │   │   ├── google-oauth.service.d.ts.map
│   │   │   ├── google-oauth.service.js
│   │   │   ├── google-oauth.service.js.map
│   │   │   └── utils
│   │   │       ├── google.guards.d.ts
│   │   │       ├── google.guards.d.ts.map
│   │   │       ├── google.guards.js
│   │   │       ├── google.guards.js.map
│   │   │       ├── google.serializer.d.ts
│   │   │       ├── google.serializer.d.ts.map
│   │   │       ├── google.serializer.js
│   │   │       ├── google.serializer.js.map
│   │   │       ├── google.strategy.d.ts
│   │   │       ├── google.strategy.d.ts.map
│   │   │       ├── google.strategy.js
│   │   │       └── google.strategy.js.map
│   │   └── jwt
│   │       ├── jwt.strategy.d.ts
│   │       ├── jwt.strategy.d.ts.map
│   │       ├── jwt.strategy.js
│   │       ├── jwt.strategy.js.map
│   │       ├── local.strategy.d.ts
│   │       ├── local.strategy.d.ts.map
│   │       ├── local.strategy.js
│   │       └── local.strategy.js.map
│   ├── routines
│   │   ├── dto
│   │   │   ├── routine-list.dto.d.ts
│   │   │   ├── routine-list.dto.d.ts.map
│   │   │   ├── routine-list.dto.js
│   │   │   └── routine-list.dto.js.map
│   │   ├── entities
│   │   │   ├── routine.entity.d.ts
│   │   │   ├── routine.entity.d.ts.map
│   │   │   ├── routine.entity.js
│   │   │   └── routine.entity.js.map
│   │   ├── routines.controller.d.ts
│   │   ├── routines.controller.d.ts.map
│   │   ├── routines.controller.js
│   │   ├── routines.controller.js.map
│   │   ├── routines.module.d.ts
│   │   ├── routines.module.d.ts.map
│   │   ├── routines.module.js
│   │   ├── routines.module.js.map
│   │   ├── routines.service.d.ts
│   │   ├── routines.service.d.ts.map
│   │   ├── routines.service.js
│   │   └── routines.service.js.map
│   ├── sbd_records
│   │   ├── dto
│   │   │   ├── best-record.dto.d.ts
│   │   │   ├── best-record.dto.d.ts.map
│   │   │   ├── best-record.dto.js
│   │   │   ├── best-record.dto.js.map
│   │   │   ├── every-record.dto.d.ts
│   │   │   ├── every-record.dto.d.ts.map
│   │   │   ├── every-record.dto.js
│   │   │   └── every-record.dto.js.map
│   │   ├── entities
│   │   │   ├── sbd_record.entity.d.ts
│   │   │   ├── sbd_record.entity.d.ts.map
│   │   │   ├── sbd_record.entity.js
│   │   │   └── sbd_record.entity.js.map
│   │   ├── sbd_records.controller.d.ts
│   │   ├── sbd_records.controller.d.ts.map
│   │   ├── sbd_records.controller.js
│   │   ├── sbd_records.controller.js.map
│   │   ├── sbd_records.module.d.ts
│   │   ├── sbd_records.module.d.ts.map
│   │   ├── sbd_records.module.js
│   │   ├── sbd_records.module.js.map
│   │   ├── sbd_records.service.d.ts
│   │   ├── sbd_records.service.d.ts.map
│   │   ├── sbd_records.service.js
│   │   └── sbd_records.service.js.map
│   ├── sbd_statistics
│   │   ├── entities
│   │   │   ├── sbd_statistics.entity.d.ts
│   │   │   ├── sbd_statistics.entity.d.ts.map
│   │   │   ├── sbd_statistics.entity.js
│   │   │   └── sbd_statistics.entity.js.map
│   │   ├── sbd_statistics.controller.d.ts
│   │   ├── sbd_statistics.controller.d.ts.map
│   │   ├── sbd_statistics.controller.js
│   │   ├── sbd_statistics.controller.js.map
│   │   ├── sbd_statistics.module.d.ts
│   │   ├── sbd_statistics.module.d.ts.map
│   │   ├── sbd_statistics.module.js
│   │   ├── sbd_statistics.module.js.map
│   │   ├── sbd_statistics.service.d.ts
│   │   ├── sbd_statistics.service.d.ts.map
│   │   ├── sbd_statistics.service.js
│   │   └── sbd_statistics.service.js.map
│   ├── tsconfig.build.tsbuildinfo
│   ├── typeorm
│   │   └── entities
│   │       ├── User.d.ts
│   │       ├── User.d.ts.map
│   │       ├── User.js
│   │       └── User.js.map
│   ├── types
│   │   ├── request.type.d.ts
│   │   ├── request.type.d.ts.map
│   │   ├── request.type.js
│   │   ├── request.type.js.map
│   │   ├── user.type.d.ts
│   │   ├── user.type.d.ts.map
│   │   ├── user.type.js
│   │   └── user.type.js.map
│   ├── user
│   │   ├── dto
│   │   │   ├── create-user.dto.d.ts
│   │   │   ├── create-user.dto.d.ts.map
│   │   │   ├── create-user.dto.js
│   │   │   ├── create-user.dto.js.map
│   │   │   ├── user-login.dto.d.ts
│   │   │   ├── user-login.dto.d.ts.map
│   │   │   ├── user-login.dto.js
│   │   │   └── user-login.dto.js.map
│   │   ├── user.controller.d.ts
│   │   ├── user.controller.d.ts.map
│   │   ├── user.controller.js
│   │   ├── user.controller.js.map
│   │   ├── user.module.d.ts
│   │   ├── user.module.d.ts.map
│   │   ├── user.module.js
│   │   ├── user.module.js.map
│   │   ├── user.service.d.ts
│   │   ├── user.service.d.ts.map
│   │   ├── user.service.js
│   │   └── user.service.js.map
│   ├── users
│   │   ├── dto
│   │   │   ├── users-info.dto.d.ts
│   │   │   ├── users-info.dto.d.ts.map
│   │   │   ├── users-info.dto.js
│   │   │   └── users-info.dto.js.map
│   │   ├── entities
│   │   │   ├── user.entity.d.ts
│   │   │   ├── user.entity.d.ts.map
│   │   │   ├── user.entity.js
│   │   │   └── user.entity.js.map
│   │   ├── users.controller.d.ts
│   │   ├── users.controller.d.ts.map
│   │   ├── users.controller.js
│   │   ├── users.controller.js.map
│   │   ├── users.module.d.ts
│   │   ├── users.module.d.ts.map
│   │   ├── users.module.js
│   │   ├── users.module.js.map
│   │   ├── users.service.d.ts
│   │   ├── users.service.d.ts.map
│   │   ├── users.service.js
│   │   └── users.service.js.map
│   └── utils
│       ├── env.d.ts
│       ├── env.d.ts.map
│       ├── env.js
│       └── env.js.map
├── nest-cli.json
├── package-lock.json
├── package.json
├── src
│   ├── alarms
│   │   ├── alarms.controller.ts
│   │   ├── alarms.module.ts
│   │   ├── alarms.service.ts
│   │   └── entities
│   │       └── alram.entity.ts
│   ├── app.module.ts
│   ├── config
│   │   └── typeorm.config.ts
│   ├── exception
│   │   ├── HttpError.ts
│   │   └── HttpExceptionFilter.ts
│   ├── exercises
│   │   ├── dto
│   │   │   ├── every-date.dto.ts
│   │   │   └── history-of-month.dto.ts
│   │   ├── entities
│   │   │   └── exercise.entity.ts
│   │   ├── exercises.controller.ts
│   │   ├── exercises.module.ts
│   │   └── exercises.service.ts
│   ├── follows
│   │   ├── entities
│   │   │   └── follow.entity.ts
│   │   ├── follows.controller.ts
│   │   ├── follows.module.ts
│   │   └── follows.service.ts
│   ├── main.ts
│   ├── oauth
│   │   ├── google-oauth
│   │   │   ├── dto
│   │   │   │   └── google-user.dto.ts
│   │   │   ├── google-oauth.controller.spec.ts
│   │   │   ├── google-oauth.controller.ts
│   │   │   ├── google-oauth.module.ts
│   │   │   ├── google-oauth.service.spec.ts
│   │   │   ├── google-oauth.service.ts
│   │   │   └── utils
│   │   │       └── google.strategy.ts
│   │   └── jwt
│   │       └── jwt.strategy.ts
│   ├── routines
│   │   ├── dto
│   │   │   └── routine-list.dto.ts
│   │   ├── entities
│   │   │   └── routine.entity.ts
│   │   ├── routines.controller.ts
│   │   ├── routines.module.ts
│   │   └── routines.service.ts
│   ├── sbd_records
│   │   ├── dto
│   │   │   ├── best-record.dto.ts
│   │   │   └── every-record.dto.ts
│   │   ├── entities
│   │   │   └── sbd_record.entity.ts
│   │   ├── sbd_records.controller.ts
│   │   ├── sbd_records.module.ts
│   │   └── sbd_records.service.ts
│   ├── sbd_statistics
│   │   ├── entities
│   │   │   └── sbd_statistics.entity.ts
│   │   ├── sbd_statistics.controller.ts
│   │   ├── sbd_statistics.module.ts
│   │   └── sbd_statistics.service.ts
│   ├── types
│   │   ├── jwt.d.ts
│   │   └── request.d.ts
│   ├── users
│   │   ├── dto
│   │   │   └── users-info.dto.ts
│   │   ├── entities
│   │   │   └── user.entity.ts
│   │   ├── users.controller.ts
│   │   ├── users.module.ts
│   │   └── users.service.ts
│   └── utils
│       └── env.ts
├── test
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
├── tsconfig.build.json
└── tsconfig.json

```