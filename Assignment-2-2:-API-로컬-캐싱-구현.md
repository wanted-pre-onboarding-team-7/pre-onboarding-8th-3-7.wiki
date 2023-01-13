- Best Practice 선정: 차지환
- 담당자: 유서경



### 📝 API 로컬 캐싱 구현
- `LocalCacheService` 클래스에서 keyword를 기반으로 `cache` 내 데이터가 없는 경우 API를 호출하여 해당 데이터를 `Map`에 저장하고, `cache` 내 데이터가 있는 경우 캐시 데이터를 반환
 - Map: key-value 저장 시 객체와 달리 override를 허용하지 않아 object injection attack을 방지할 수 있으며, 정보의 추가-삭제가 빈번히 발생하는 로직에서 객체보다 성능이 좋음
 - 참고 문서: [MDN Map](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Map)

```ts
export interface CacheService {
  httpClient: HttpClient;
  cache: Map<string, Results>;
  keyword: string;
  getResultsByKeyword: GetResultByKeyword;
  _isCacheExist: () => boolean;
  _getCacheResults: () => Results;
  _getApiResult: () => Results;
}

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










### 📝 SearchApiService 레이어 분리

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




- 사용 
```tsx
function Home() {
  const searchApi = useSearchApi();
  ...
  const response = await searchApi.getResultsByKeyword(e.target.value);
  ...

```


