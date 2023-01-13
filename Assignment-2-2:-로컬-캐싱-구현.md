- Best Practice 선정: 차지환
- 담당자: 유서경



### 📝 로컬 데이터 저장 로직 구현 (Recoil-Persist)




```tsx


```


```tsx


```

```tsx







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


```