# useQuery 관련 hook

## ex) useMeet

```ts
const useMeet = (payload: MeetPayload) => {
  const { page, size, location, type } = payload
  return useQuery(
    [QUERY_KEY.MEET, page, size, location, type],
    () => getMeet(payload),
    {
      keepPreviousData: true,
    },
  )
}

export default useMeet
```

### useQuery
- get 요청을 할 때(조회, 상세 조회 등) 주로 사용하는 함수
- 인자로 쿼리 키(배열 형태), 쿼리 함수(promise return), options(optional)를 필요로 한다.

### 의존성 배열
- 원래 쿼리 키는 1개 뿐이지만 React Query도 useEffect 처럼 의존성 배열이 존재한다. 의존성 배열안에는 주로 이 값으로 인해 api를 refetch 해야 할 경우에 대한 state를 추가 한다. (해당 hook에선 page, size, location, type의 값이 변경될 때 마다 그 변경 된 값으로 api를 호출 하여 refetch 해야 하기 때문에 추가한 것)

### keepPreviousData
- true일 경우 해당 query의 data는 query key가 변경되더라도, 새 데이터가 요청되는 동안 마지막으로 성공한 fetch data로 유지된다.
- 해당 hook에선 페이지네이션으로 인해 쿼리 키가 변경되어도 새 데이터를 받아와 refetching 되기 전까지 이전 데이터 값을 유지하게 된다. 즉, 값이 비어서 빈 배열일 때 등장하는 UI가 더 이상 나오지 않게 된다.

### enabled
- enabled에 들어간 값이 존재할 경우에만 해당 hook이 실행 되도록 하는 옵션

```ts
const useMeetDetail = (eventId: number) => {
  return useQuery(['meetDetail', eventId], () => getMeetDetail(eventId), {
    enabled: !!eventId,
  })
}
```
- useMeetDetail의 경우 eventId가 존재할 경우에만 해당 hook이 실행 됨

# useMutation 관련 hook

## ex) useRequestCandidate
```ts
const useRequestCandidate = (
  eventId: number,
  setIsCompleted: Dispatch<SetStateAction<boolean>>,
  setIsCandidate: Dispatch<SetStateAction<boolean>>,
) => {
  const queryClient = useQueryClient()
  return useMutation(
    (payload: MeetApplyRequest) => postRequestCandidate(payload),
    {
      onSuccess: () => {
        queryClient.invalidateQueries([QUERY_KEY.MEET_CANDIDATE_VIEW, eventId])
        setIsCompleted(true)
        setIsCandidate(true)
      },
      onError: () => {
        setIsCandidate(false)
      },
    },
  )
}

export default useRequestCandidate
```

### useMutation
- 데이터를 생성 / 업데이트 / 삭제 할 때 사용 하는 hook
- 주로 mutate 함수를 가져오며 mutate는 mutate 를 호출해서 mutation 을 실행시킬 수 있도록 한다. 
(쉽게 말하면 patch, post, delete 등의 동작을 할 수 있도록 도와주는 함수)
- 인자로는 mutate할 api 함수, options(optional)를 필요로 한다. -> api 함수에 매개 변수가 존재하는건 mutate에 넣는 인자 값이 api 함수의 매개변수로 들어오기 때문이다. 이는 useMutation에서만 가능하다. (useQuery 에서는 불가능)

### useQueryClient
- queryClient instance를 반환 하는 hook
- 주로 prefetchQuery, invalidateQueries, removeQueries 등의 메서드를 사용하기 위해 사용

### invalidateQueries
- 저장 되어 있던 쿼리 키에 대해 캐시된 데이터를 새로 fetch 된 데이터로 교체 하도록 도와주는 메서드(쿼리 무효화)
- 즉, 해당 훅에서는 요청이 성공적으로 진행 되면 신청자 조회 데이터를 변경 된 데이터로 교체하는 것을 의미한다.
- 인자로 새롭게 fetching 할 쿼리 키를 넣은 배열을 필요로 한다.

### onSuccess
- 요청 성공 시 실행되는 콜백 함수
- 매개 변수에는 response 데이터를 받아올 수 있다. 

### onError
- 요청 실패 시 실행되는 콜백 함수
- 매개 변수로 error 객체를 받아오게 된다.

## 입문 할 때 보면 좋은 글
- [kimhyo_0218 - react query 시리즈](https://velog.io/@kimhyo_0218/React-Query-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EC%BF%BC%EB%A6%AC-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-useQuery)
- [jkl1545 - react-query](https://velog.io/@jkl1545/React-Query)

