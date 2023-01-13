
- 참고코드 : 수창님
- 🙋🏻‍♀️ 담당자 : 경지윤

# 1. Axios 인스턴스 생성 
- `axiosClient.ts`
  - 클래스로 인스턴스 생성 
  - response 미들웨어를 생성하여 응답값을 받기전에 7개씩 `slice` 적용
  - get 메소드 응답횟수 콘솔, async-await 코드 제거 

```tsx
import axios from 'axios';
import { HttpClient } from '../utils/types';

class AxiosClient implements HttpClient {
  instance;
  count;
  constructor(baseURL: string) {
    this.instance = axios.create({ baseURL });
    this.count = 0;
    this._responseMiddleware();
  }
  _responseMiddleware() {
    this.instance.interceptors.response.use((response) => {
      return response.data.slice(0, 7);
    });
  }
  get(keyword: string) {
    const res = this.instance.get(`?q=${keyword}`);
    this.count++;
    console.info('calling api:' + this.count);
    return res;
  }
}

export default AxiosClient;

```

# 2. API 코드 작성 및 타입 지정
- 타입 지정 인터페이스 `HttmlClient`를 그대로 구현 
```tsx
export interface HttpClient {
  instance: AxiosInstance;
  count: number;
  _responseMiddleware: () => void;
  get: (url: string) => any; //FIXME: 타입 추가
}
```

- `api.ts`
  - <s>해당 파일 삭제</s> => context 구현시 위의 axiosClient 를 주입해서 사용 

```tsx
import axiosClient from './axiosClient';

const BASE_URL: string = 'http://localhost:4000/sick';
const client = new axiosClient(BASE_URL);

export const getResult = (keyword: string) => client.get(keyword);

```
