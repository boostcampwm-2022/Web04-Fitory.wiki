> 작성자 : 김동규

아래 이미지는 홈 페이지 기준 네트워크 정보이다.

네트워크 Waterfall 현상이 발생했다..😱

<img src="https://user-images.githubusercontent.com/33220404/207352853-cfd1cadd-b9e7-454b-b3ff-85cdbfbe4f6d.png" width=800 />

<br />

React Query의 `useQuery` 메서드는 모두 병렬적으로 실행되는 것으로 알고 있었는데..

그런데 가만보니 모든 네트워크 요청에 대해 병목 현상이 발생한 것은 아니다!

'best'와 'profile'로 시작하는 이름의 요청만이 이전 요청을 기다리고 있다.

해당 부분의 코드를 보았다.

<br />

```ts
const UserInfoSummary = () => {
  const { userInfo } = useUserInfo(authStorage.get());
  const { exerciseProfile } = useExerciseProfile();
  const { bestChallengeScore } = useBestChallengeScore();

  ...

```

`UserInfoSummary` 컴포넌트에서 `useQuery`를 사용한 3가지 Hook이 한번에 사용되고 있었다.

요놈들이 범인이다!! 

가장 맨 위에 있는 `useUserInfo` Hook의 네트워크 요청이 종료되면 `useExerciseProfile` Hook이 실행되고, 똑같은 방식으로 마지막에 `useBestChallengeScroe` Hook이 실행되는 것이다.

<br />

`useQuery`는 원래 병렬적으로 실행된다. 그런데 왜 병목현상이 일어날까?

바로 `Suspense` 때문이었다.

<br />

```ts
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      suspense: true,
      retry: false,
      staleTime: DEFAULT_STALE_TIME,
    },
  },
});
```

위 코드로 `Suepense`를 사용하는 것을 Default로 설정하고, 이에 따라 네트워크 요청 간 로딩 화면이 렌더링되도록 했다.

이처럼 `Suspense`와 `useQuery`를 함께 사용하면 네트워크 병목 현상이 발생한다.

**하나의 컴포넌트 내에 있는 첫 번째 `useQuery`가 내부적으로 Promise를 던지고 다른 `useQuery`가 실행되기 전에 컴포넌트를 일시 중단하기 때문이다.**

**즉, `Suspense`가 Promise를 캐치하여 pending 상태인 경우 로딩 화면을 렌더링하고, children 컴포넌트를 실행시키지 않는 것이다.**

<br />

원인은 알았다. 그럼 어떻게 해결할까?

React Query v4의 `useQueries` 메서드를 사용하면 된다.

우리는 React Query v3을 사용하고 있다. 그리고 React Query v3의 `useQueries`는 `Suspense`를 지원하지 않는다..🤣

v4로 마이그레이션하기에는 많은 코드와 구조를 변경해야 하고, 투자할 시간조차 없다..

<br />

어떻게 해야할까..? 그냥 Waterfall로 나둘까..?

이 것을 해결한다해도 사실 성능이 크게 개선되지는 않는다. 

하지만 해결해보고 싶었다.

<br />

그러다 하나의 해결법이 생각이 났다.

`Suspense`는 Promise를 캐치하여 pending 상태일 경우 해당 컴포넌트의 동작을 멈춘다고 했다.

그!러!면! 하나의 컴포넌트의 `useQuery` 메서드가 하나면 되겠네?

컴포넌트를 서버 데이터 관심사를 기준으로 분리하자! (단, 단방향 구조로 분리하면 안된다.)

<br />

<img width="900" alt="image" src="https://user-images.githubusercontent.com/33220404/207360867-f3553276-81c2-43ba-9ce6-44fdd07d8afa.png">

<br />
<br />

위 이미지와 같이 `UserInfoSummary` 컴포넌트에 대해 서버 데이터 관심사를 기준으로 3개의 자식 컴포넌트를 분리했다.

그러자!

<img src="https://user-images.githubusercontent.com/33220404/207361522-3b0bde41-b020-4093-a1bd-4237f83b0ee2.png" width=800 />

<br />
<br />

Waterfall이 사라졌다! 모든 네트워크 요청이 병렬로 수행된다.

각 페이지별 네트워크 요청 시간이 약 100ms 정도 줄어들었다.

<br />

홈 페이지 뿐만 아니라 모든 페이지에도 컴포넌트 분리 작업을 수행했다. (개선할 수 있는 것만)

React Query v4로 마이그레이션해야 하나.. 직접 `Suspense`를 개발해야 하나.. 걱정했지만, 다행히 비교적 쉽게 해결했다.

역시나 라이트 하우스를 찍어보니 유의미한 성능 차이는 보이지 않는다.

그러나 네트워크 Waterfall 요청에 대한 문제를 제기한 것과, 이를 병렬 요청으로 개선했다는 것에 뿌듯하다.

(다음부터는 React Query v4 쓰자..!)