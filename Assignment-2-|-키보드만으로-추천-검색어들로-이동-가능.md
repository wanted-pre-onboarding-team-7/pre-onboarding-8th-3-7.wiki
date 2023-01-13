* 🙋🏻‍♀️ 담당자 : 이수창, 차지환
* 💻 Best Practice: 이수창
# 📝 키보드만으로 추천 검색어들로 이동 가능
- 커스터마이징한 훅을 활용하여 구현
- `arrowdown,arrowup,enter`의 키보드 이벤트를 활용하여 검색어 이동
```ts
import React, { useState, useRef, KeyboardEvent } from 'react';

type KeyboardProps = [
  currentIndex: number,
  ulRef: React.RefObject<HTMLUListElement>,
  handleKeyPress: (event: React.KeyboardEvent<HTMLInputElement>) => void,
];

export default function useKeyboard(
  dataLength: number,
  setKeyword: React.Dispatch<React.SetStateAction<string>>,
): KeyboardProps {
  const [currentIndex, setCurrentIndex] = useState<number>(-1);
  const ulRef = useRef<HTMLUListElement>(null);

  const handleKeyPress = (e: KeyboardEvent<HTMLInputElement>) => {
    if (dataLength > 0) {
      switch (e.key) {
        case 'ArrowDown':
          setCurrentIndex(currentIndex + 1);
          if (ulRef.current?.childElementCount === currentIndex + 1)
            setCurrentIndex(0);
          break;
        case 'ArrowUp':
          setCurrentIndex(currentIndex - 1);
          if (currentIndex <= 0) {
            setCurrentIndex(ulRef.current!.childElementCount - 1);
          }
          break;
        case 'Enter':
          setKeyword(
            ulRef.current?.children[currentIndex].textContent?.substring(
              2,
            ) as string,
          );
          break;
      }
    }
  };

  return [currentIndex, ulRef, handleKeyPress];
}
```

