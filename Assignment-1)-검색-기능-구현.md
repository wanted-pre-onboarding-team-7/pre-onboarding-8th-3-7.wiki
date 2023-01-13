#### 🙋🏻‍♀️ 담당자 : 김수진, 김형욱

# 📝 UI 구현
* 💻 참고코드 : 차지환

![1](https://user-images.githubusercontent.com/56298540/212278535-09f4ce6a-f0fe-48d8-aadc-5096b031a5d2.PNG)
![image](https://user-images.githubusercontent.com/56298540/212279221-b4576c30-150d-495d-8ff7-43aee33e6371.png)


* `SearchResult.tsx`
    * 삼항연산자로 인해 길어질 수 있는 컴포넌트를 키워드 입력 유무에 따라 `SearchKeyword`와 `NoSearchKeyword`로  분리

```tsx
return (
    <div className={styles.container}>
      {keyword.length ? (
        <SearchKeyword
          data={data}
          ulRef={ulRef}
          currentIndex={currentIndex}
          keyword={keyword}
        />
      ) : (
        <NoSearchKeyword />
      )}
    </div>
  );
```


# 2) 볼드처리
- 수진님이 작성