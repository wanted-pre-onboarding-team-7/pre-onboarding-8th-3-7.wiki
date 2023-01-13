- Best Practice 선정: 차지환
- 담당자: 유서경



### 📝 로컬 데이터 저장 로직 구현 (Recoil-Persist)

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


