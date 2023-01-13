- 수진님(임) 이 작성

# debounce

- 입력마다 API를 호출하지 않도록 API 호출 횟수를 줄이기 위해 디바운스 기법을 이용해 불필요한 API 요청이 가는 것을 방지
- 커스텀 훅을 생성해 디바운스 구현

<br/>

**useDebounce.ts**
```js
function useDebounce(value: string, delay: number) {
  const [debouncedKeyword, setDebouncedKeyword] = useState(value);
  const [isLoading, setIsLoading] = useState(false); //loading UI 관련 부분

  useEffect(() => {
    setIsLoading(true); //loading UI 관련 부분
    const timer = setTimeout(() => {
      setDebouncedKeyword(value);
      setIsLoading(false); //loading UI 관련 부분
    }, delay);

    return () => {
      clearTimeout(timer);
    };
  }, [value, delay]);

  return { debouncedKeyword, isLoading };
}

export default useDebounce;
```


**Home.tsx**
```js
import useSearchKeyword from '../hooks/useSearchKeyword'; //API 실행 훅

const { debouncedKeyword, isLoading } = useDebounce(keyword, 500);

useSearchKeyword(debouncedKeyword, setData);
```
- 일정 시간 후(0.5초)에 input에 입력된 값를 반환하게 되어 API 호출 횟수 감소

# loading UI
- 검색어가 입력되고 setTimeout으로 지연되는 시간 동안 검색 중임을 알리는 UI 구현
```js
```