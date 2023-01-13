* 🙋🏻‍♀️ 담당자: 유서경
* 💻 Best Practice: 차지환


# 📝 SearchApiService 레이어 분리
## 사용 예시
- `keyword` 기반 검색 결과를 리턴하는 `SearchApiProvider`를 `App` 내 모든 컴포넌트에서 접근 가능하도록 레이어 분리
- API 호출을 관리하는 `AxiosClient`를 로컬 캐싱을 구현한 `LocalCacheService`에 주입하여 사용

```tsx
src/index.tsx
const BASE_URL: string = 'http://localhost:4000/sick';
const httpClient = new AxiosClient(BASE_URL);
const cacheService = new LocalCacheService(httpClient);

root.render(
  <React.StrictMode>
    <SearchApiProvider cacheService={cacheService}>
      <App />
    </SearchApiProvider>
  </React.StrictMode>,
);
```
- `Home`컴포넌트에서 `useSearchApi` 훅을 사용하여 `getResultsByKeyword` 메소드로 키워드에 따른 검색 결과 반환받음
```tsx
function Home() {
  const searchApi = useSearchApi();
  ...
  const response = await searchApi.getResultsByKeyword(e.target.value); //e.target.value: 사용자가 입력한 키워드
  ...

```
## 구현 코드

- `getResultsByKeyword` 메소드를 context로 전달하여 사용
- `{} as ISearchApiContext`로 context 초기화하여 `null`로 초기화시 발생하는 타입스크립트 오류 방지
```ts
interface ISearchApiService {
  cacheService: CacheService;
  children: React.ReactNode;
}

```

```tsx
src/context.SearchApiService
const SearchApiContext = createContext<ISearchApiContext>(
  {} as ISearchApiContext,
);

export const useSearchApi = () => useContext(SearchApiContext);

export const SearchApiProvider: React.FC<ISearchApiService> = ({
  cacheService,
  children,
}) => {

  const getResultsByKeyword: GetResultByKeyword =
    cacheService.getResultsByKeyword.bind(cacheService);

  return (
    <SearchApiContext.Provider
      value={{
        getResultsByKeyword,
      }}
    >
      {children}
    </SearchApiContext.Provider>
  );
};
```




# 📝 LocalCacheService 클래스에서 API 로컬 캐싱 구현
## 구현 방법
- 생성 시 API 호출 로직을 담당하는 `_httpClient`를 주입받고 `_cache`를 `Map();`으로 초기화
   - Map: key-value 저장 시 객체와 달리 override를 허용하지 않아 object injection attack을 방지할 수 있으며, 정보의 추가-삭제가 빈번히 발생하는 로직에서 객체보다 성능이 좋음
   - 참고 문서: [MDN Map](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Map)

- `getResultsByKeyword` method: keyword를 인자로 받아 `cache` 내 데이터가 없는 경우 API를 호출하여 해당 데이터를 저장하고, `cache` 내 데이터가 있는 경우 캐시 데이터를 반환
   - 브라우저 저장소를 별도로 사용하지 않고 앱 내에서 자체 로컬 캐싱
   - API의 최신 데이터를 갱신하기 위해 앱이 종료되면 로컬 캐시 데이터도 함께 삭제



- `interface`에서 private field/method 지원하지 않아 `_`를 사용하여 암묵적으로 표기. `getResultsByKeyword`를 제외하고 모든 field/method는 private으로 사용




```ts
export interface CacheService {
  _httpClient: HttpClient;
  _cache: Cache;
  _keyword: string;
  getResultsByKeyword: GetResultByKeyword;
  _isCacheExist: () => boolean;
  _getCacheResults: () => Results;
  _getApiResult: () => Results;
}

export type Cache = Map<string, Results>;
export interface Result {
  sickCd: string;
  sickNm: string;
}
export type Results = Array<Result>;

```


```tsx
export class LocalCacheService implements CacheService {
  _httpClient;
  _cache;
  _keyword = '';

  constructor(httpClient: HttpClient) {
    this._httpClient = httpClient;
    this._cache = new Map();
  }

  getResultsByKeyword(keyword: string) {
    this._keyword = keyword;
    if (this._isCacheExist()) {
      return this._getCacheResults();
    }
    return this._getApiResult();
  }

  _isCacheExist() {
    return this._cache.has(this._keyword);
  }

  _getCacheResults() {
    return this._cache.get(this._keyword);
  }

  _getApiResult() {
    return this._httpClient.get(this._keyword).then((newResults: Results) => {
      this._cache.set(this._keyword, newResults);
      return newResults;
    });
  }
}
```













