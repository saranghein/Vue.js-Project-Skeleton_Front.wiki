[ApiService](#ApiService)<br>
[formatDateToShort(isoDate)](#formatDate)

## ApiService
- api 통신 연결을 효율적으로 진행하기 위해 공통적으로 쓰이는 get, put, post 등을 활용한 재사용 함수를 apiService.js 파일에 만들어 사용
- 각각의 스토어에서 해당 함수를 가져와서 작업

### 예시
```javascript
import axios from 'axios';
import { API_URL } from '@/util/constants.js';

const ApiService = {
  /**
   * GET 요청을 실행합니다.
   * @param {string} resource - 기본 리소스 경로 (예: 'money')
   * @param {string} [slug=''] - 세부 리소스 ID 또는 경로 (예: '123' → 'money/123')
   * @returns {Promise<AxiosResponse>} - Axios 응답 Promise
   */
  get(resource, slug = '') {
    return axios.get(`${API_URL}${resource}/${slug}`).catch((error) => {
      throw new Error(`[RWV] ApiService ${error}`);
    });
  },

  /**
   * POST 요청을 실행합니다.
   * @param {string} resource - 요청할 API 리소스 경로
   * @param {object} params - 요청 본문에 포함될 데이터 (예: { name: 'Test' })
   * @returns {Promise<AxiosResponse>} - Axios 응답 Promise
   */
  post(resource, params) {
    return axios.post(`${API_URL}${resource}`, params);
  },
// 생략
};

export default ApiService;

/**
 * 거래 내역 관련 API 서비스
 */
export const TransactionService = {
  /**
   * 거래 내역 전체를 조회합니다.
   * @returns {Promise<AxiosResponse>} - 거래 데이터 리스트 반환
   */
  get() {
    return ApiService.get('money');
  },

  delete(id) {
    return ApiService.delete(`money/${id}`);
  },
};
// 생략
```

## formatDate
- 날짜 문자열을 'YY.MM.DD' 형식으로 변환하는 유틸 함수

```javascript
/**
 * 날짜 문자열을 'YY.MM.DD' 형식으로 변환
 * @param {string} isoDate - 예: '2025-04-01T00:00:00'
 * @returns {string} - 예: '25.04.01'
 */
export function formatDateToShort(isoDate) {
  if (!isoDate) return '';

  const date = new Date(isoDate);

  if (isNaN(date.getTime())) return '';

  const year = String(date.getFullYear()).slice(2);
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');

  return `${year}.${month}.${day}`;
}
```