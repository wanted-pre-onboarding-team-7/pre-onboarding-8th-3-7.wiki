* 🙋🏻‍♀️ 담당자 : 김수진, 김형욱

# 📝 UI 구현
* 💻 Best Practice: 차지환

![1](https://user-images.githubusercontent.com/56298540/212278535-09f4ce6a-f0fe-48d8-aadc-5096b031a5d2.PNG)
![image](https://user-images.githubusercontent.com/56298540/212279221-b4576c30-150d-495d-8ff7-43aee33e6371.png)

# 📝 볼드처리
* 💻 Best Practice: 김형욱
    * 볼드처리하는 컴포넌트 `KeywordEmphasize.tsx`를 작성
    * 반복 작성되는 `sickNm.split(keyword)`를 `splitSickNm ` 변수로 작성
    * split 메소드를 적용해 배열처리된 `SickNm`을 map 메소드를 적용해 볼드 처리

```tsx
import styles from './SearchResult.module.css';

type Props = {
  keyword: string;
  sickNm: string;
  isFocus: boolean;
};

export const KeywordEmphasize = ({ keyword, sickNm, isFocus }: Props) => {
  const splitSickNm = sickNm.split(keyword);

  return (
    <li
      className={`${styles['recent-keyword']} ${
        isFocus ? styles['hovered'] : ''
      }`}
    >
      <span className={styles.keyword}>🔍</span>
      <div>
        {splitSickNm.map((character, idx) =>
          idx + 1 !== splitSickNm.length ? (
            <span key={idx}>
              {character}
              <strong>{keyword}</strong>
            </span>
          ) : (
            <span key={idx}>{character}</span>
          ),
        )}
      </div>
    </li>
  );
};
```