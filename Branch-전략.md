![branch drawio](https://user-images.githubusercontent.com/70889358/200240765-1f1f8e3e-4c51-4297-9d95-fe5be439b311.png)

- **master** : 의미 있는 변화와 작업이 완료된 코드에 대해 Merge 해요. master에 Merge된 코드는 자동으로 배포가 돼요.
- **dev** : feature 단위 개발이 완료되면 Merge 해요.
- ~~**feat-#issue** : feature 단위의 개발을 진행해요.~~
- **feat/${영역}-${대분류}-${중분류}-${소분류}** : 화면 단위의 branch를 생성해요.

  - 소분류는 optional! 필요하면 추가해요.
  - snake_case로 작성해요.
  - 예시) feat/FE-home-main
