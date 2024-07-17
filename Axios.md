# Axios란?
> Axios는 JavaScript에서 HTTP 요청을 간편하게 처리할 수 있게 해주는 인기 있는 라이브러리입니다.<br>
> 사용이 간편하며, Promise 기반으로 비동기 작업을 처리할 수 있습니다.

# 설치

+ npm을 통한 설치

```bash
npm install axios
```

+ CDN을 통한 설치

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

# 기본사용법

+ get 요청

```javascript
const axios = require('axios');

axios.get('https://api.example.com/data')
    .then(response => {
        console.log(response.data);
    })
    .catch(error => {
        console.error('Error fetching data:', error);
    });
```

+ post 요청

```javascript
const axios = require('axios');

axios.post('https://api.example.com/data', {
    key1: 'value1',
    key2: 'value2'
})
    .then(response => {
        console.log(response.data);
    })
    .catch(error => {
        console.error('Error posting data:', error);
    });
```

# 비동기함수와 함께 사용하기

+ async/await와 함께 사용

```javascript
const axios = require('axios');

async function fetchData() {
    try {
        const response = await axios.get('https://api.example.com/data');
        console.log(response.data);
    } catch (error) {
        console.error('Error fetching data:', error);
    }
}

fetchData();
```

# 공통설정

+ 기본 url 설정

```javascript
const axios = require('axios');

const apiClient = axios.create({
    baseURL: 'https://api.example.com'
});

apiClient.get('/data')
    .then(response => {
        console.log(response.data);
    })
    .catch(error => {
        console.error('Error fetching data:', error);
    });
```

+ 요청 헤더 설정

```javascript
const axios = require('axios');

axios.defaults.headers.common['Authorization'] = 'Bearer your_token';
```

# 응답 인터셉터와 요청 인터셉터

+ 요청 인터셉터

```javascript
const axios = require('axios');

axios.interceptors.request.use(config => {
    // 요청이 보내지기 전에 수행할 작업
    console.log('Request sent:', config);
    return config;
}, error => {
    // 요청 오류가 발생했을 때 수행할 작업
    return Promise.reject(error);
});
```

+ 응답 인터셉터

```javascript
const axios = require('axios');

axios.interceptors.response.use(response => {
    // 응답 데이터 처리
    console.log('Response received:', response);
    return response;
}, error => {
    // 응답 오류 처리
    return Promise.reject(error);
});
```

# 요청 취소

+ 요청 취소 토큰 사용

```javascript
const axios = require('axios');
const CancelToken = axios.CancelToken;
const source = CancelToken.source();

axios.get('https://api.example.com/data', {
    cancelToken: source.token
}).catch(function (thrown) {
    if (axios.isCancel(thrown)) {
        console.log('Request canceled', thrown.message);
    } else {
        // 다른 오류 처리
    }
});

// 요청 취소
source.cancel('Operation canceled by the user.');
```

# 파일 업로드

```javascript
const axios = require('axios');
const FormData = require('form-data');
const fs = require('fs');

const form = new FormData();
form.append('file', fs.createReadStream('/path/to/file'));

axios.post('https://api.example.com/upload', form, {
    headers: {
        ...form.getHeaders()
    }
})
    .then(response => {
        console.log(response.data);
    })
    .catch(error => {
        console.error('Error uploading file:', error);
    });
```

# 에러 처리

```javascript
const axios = require('axios');

axios.get('https://api.example.com/data')
    .then(response => {
        console.log(response.data);
    })
    .catch(error => {
        if (error.response) {
            // 서버 응답이 2xx 범위를 벗어남
            console.error('Response error:', error.response.data);
        } else if (error.request) {
            // 요청이 만들어졌지만 응답을 받지 못함
            console.error('Request error:', error.request);
        } else {
            // 요청 설정 중 문제 발생
            console.error('Error', error.message);
        }
    });
```

# 요약

> Axios는 다양한 기능을 제공하는 강력한 HTTP 클라이언트 라이브러리입니다. <br>
> 설정과 사용이 간편하며, 비동기 작업을 Promise와 async/await로 쉽게 처리할 수 있습니다. <br>
> 공통 설정, 인터셉터, 요청 취소, 파일 업로드 등 다양한 기능을 통해 API와 상호 작용하는 작업을 효율적으로 수행할 수 있습니다. 

---

+ 작성자 : 주순태