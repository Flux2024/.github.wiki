# API란 무엇인가?
> Application Programming Interface : 컴퓨터 프로그램이 서로 소통하고 기능을 사용할 수 있게 해주는 인터페이스입니다

예를 들어 레스토랑에 비유해보자면 ->

+ 레스토랑: 음식을 제공하는 장소 (소프트웨어나 서비스)
+ 메뉴: 손님이 주문할 수 있는 음식 목록 (API)
+ 손님: 음식을 주문하는 사람 (다른 소프트웨어나 애플리케이션)
+ 주방: 음식을 만드는 곳 (서버나 백엔드 시스템)

> 손님이 레스토랑에서 음식을 주문할 때, 메뉴를 보고 원하는 음식을 선택합니다.<br>
> 손님은 주방에 직접 가서 음식을 만들지 않고, 메뉴에 있는 대로 주문만 하면 주방에서 음식을 만들어 제공합니다.<br>
> 이처럼, API는 다른 소프트웨어가 직접 데이터베이스에 접근하지 않고도 필요한 기능이나 데이터를 요청하고 받을 수 있도록 해줍니다.<br>

# API의 실제예시
+ 날씨 앱: 날씨 앱이 특정 도시의 날씨 정보를 보여줄 때, 날씨 정보를 제공하는 서버로부터 API를 통해 데이터를 받아옵니다.
+ 소셜 미디어 로그인: 웹사이트에서 Google이나 Facebook 계정으로 로그인할 때, 해당 소셜 미디어의 API를 사용하여 사용자 정보를 확인합니다.
+ 결제 시스템: 온라인 쇼핑몰에서 결제할 때, 결제 처리 API를 사용하여 신용카드 정보를 안전하게 처리합니다.

# API의 주요 개념

+ 요청(Request): 클라이언트(소프트웨어)가 API를 통해 서버(다른 소프트웨어)에 특정 작업을 요청합니다. 예를 들어, 특정 도시의 날씨 정보를 요청할 수 있습니다.
+ 응답(Response): 서버가 요청을 처리하고 결과를 클라이언트에게 돌려줍니다. 예를 들어, 요청한 도시의 날씨 정보를 반환합니다.
+ 엔드포인트(Endpoint): API가 제공하는 특정 기능이나 데이터에 접근할 수 있는 URL입니다. 예를 들어, https://api.weather.com/v1/cities/{city}/weather 같은 형식입니다.
+ HTTP 메서드: API 요청의 종류를 나타냅니다. 일반적으로 사용되는 메서드로는 GET(데이터 요청), POST(데이터 제출), PUT(데이터 갱신), DELETE(데이터 삭제) 등이 있습니다.

# JAVA환경에서의 예시
```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;

public class WeatherAPIExample {
    private static final String API_KEY = "your_api_key"; // 실제 API 키를 여기에 입력
    private static final String CITY = "Seoul";

    public static void main(String[] args) {
        try {
            // 요청할 URL 생성
            String urlString = String.format("http://api.openweathermap.org/data/2.5/weather?q=%s&appid=%s", CITY, API_KEY);
            URL url = new URL(urlString);

            // HttpURLConnection 객체 생성 및 설정
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("GET");

            // 응답 코드 확인
            int responseCode = connection.getResponseCode();
            System.out.println("Response Code: " + responseCode);

            // 응답 데이터를 읽기
            BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
            String inputLine;
            StringBuffer response = new StringBuffer();

            while ((inputLine = in.readLine()) != null) {
                response.append(inputLine);
            }
            in.close();

            // 응답 출력
            System.out.println("Response: " + response.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
+ API수행과정
1. URL 객체를 생성하여 API 엔드포인트를 설정합니다.
2. HttpURLConnection 객체를 생성하고, 요청 메서드를 GET으로 설정합니다.
3. API 요청을 보내고 응답 코드를 확인합니다.
4. 응답 데이터를 읽어서 StringBuffer에 저장하고 출력합니다.

# fetch 함수를 사용한 API 호출 예시

```javascript
// API 키와 도시 설정
const apiKey = 'your_api_key'; // 실제 API 키를 여기에 입력
const city = 'Seoul';

// URL 생성
const url = `http://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}`;

// API 호출
fetch(url)
    .then(response => {
        if (!response.ok) {
            throw new Error('Network response was not ok ' + response.statusText);
        }
        return response.json();
    })
    .then(data => {
        console.log('Weather data:', data);
    })
    .catch(error => {
        console.error('There was a problem with the fetch operation:', error);
    });
```

# axios 라이브러리를 사용한 API 호출 예시

```javascript
// API 키와 도시 설정
const apiKey = 'your_api_key'; // 실제 API 키를 여기에 입력
const city = 'Seoul';

// URL 생성
const url = `http://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}`;

// API 호출
axios.get(url)
    .then(response => {
        console.log('Weather data:', response.data);
    })
    .catch(error => {
        console.error('There was a problem with the axios operation:', error);
    });
```

> 위 예시들은 JavaScript에서 API를 호출하는 다양한 방법을 보여줍니다.<br>
> fetch 함수는 기본적으로 사용하기 좋고, axios는 더 많은 기능과 유연성을 제공합니다. 

# API이용시 고려할 요소
1. API 인증 및 보안
API를 사용할 때 인증 및 보안은 매우 중요합니다. 많은 API 제공자는 다음과 같은 인증 방법을 사용합니다:

+ API 키: API를 사용하려면 발급받은 키를 요청 헤더나 URL 매개변수에 포함해야 합니다.
+ OAuth: 사용자가 제3자 서비스에 접근할 수 있도록 권한을 위임하는 프로토콜입니다. OAuth 2.0이 가장 많이 사용됩니다.
+ JWT (JSON Web Token): 사용자 인증을 위해 토큰을 사용하는 방식입니다.

+ 인증 외에도 보안 문제를 방지하기 위해 다음을 고려해야 합니다:

   + HTTPS 사용: 데이터 전송 시 암호화를 위해 항상 HTTPS를 사용합니다.
   + 입력 데이터 검증: 요청 시 전달되는 데이터를 철저히 검증하여 SQL 인젝션 등의 공격을 방지합니다.
   + API Rate Limiting: 한 사용자가 너무 많은 요청을 보내는 것을 방지하기 위해 호출 횟수를 제한합니다.

2. API 문서화
API 문서화는 API를 이해하고 효과적으로 사용하는 데 필수적입니다. 문서화에는 다음이 포함되어야 합니다:

+ 엔드포인트 목록: 사용 가능한 모든 API 엔드포인트와 각 엔드포인트의 URL.
+ 요청 형식: 각 엔드포인트에 필요한 HTTP 메서드(GET, POST, PUT, DELETE 등)와 요청 매개변수.
+ 응답 형식: 응답 데이터의 구조와 예시.
+ 오류 코드: 발생할 수 있는 오류와 이에 대한 설명.

3. 상태 코드
API 응답은 보통 HTTP 상태 코드를 포함합니다. 주요 상태 코드는 다음과 같습니다:

+ 200 OK: 요청이 성공적으로 처리됨.
+ 201 Created: 새로운 리소스가 성공적으로 생성됨.
+ 400 Bad Request: 잘못된 요청.
+ 401 Unauthorized: 인증 필요.
+ 403 Forbidden: 권한 없음.
+ 404 Not Found: 요청한 리소스를 찾을 수 없음.
+ 500 Internal Server Error: 서버에서 문제가 발생함.

4. API 버전 관리
API는 시간이 지남에 따라 변경될 수 있으며, 이러한 변경이 기존 사용자를 방해하지 않도록 버전 관리를 해야 합니다. 일반적인 방법은 URL에 버전을 포함하는 것입니다. 예를 들어:

+ https://api.example.com/v1/resource
+ https://api.example.com/v2/resource

5. API의 다양한 유형
API는 여러 유형이 있습니다. 가장 흔한 유형은 다음과 같습니다:

+ RESTful API: 자원을 URL로 표시하고 HTTP 메서드를 사용하여 조작하는 API.
+ SOAP API: XML 기반의 프로토콜을 사용하여 데이터를 교환하는 API.
+ GraphQL API: 클라이언트가 필요한 데이터만 요청할 수 있도록 하는 쿼리 언어 기반 API.

6. 데이터 형식
API는 다양한 데이터 형식을 사용합니다. 가장 일반적인 형식은 JSON이며, XML도 자주 사용됩니다.<br>
JSON은 가독성이 높고 JavaScript와 자연스럽게 연동되기 때문에 많이 사용됩니다.

7. 오류 처리
API를 사용할 때 발생할 수 있는 오류를 잘 처리해야 합니다.<br>
클라이언트 측에서는 예상치 못한 오류가 발생할 때 사용자에게 적절한 메시지를 보여주고, 로그를 남겨 디버깅에 도움을 주어야 합니다.

8. API 테스트 및 디버깅
API를 개발하거나 사용할 때는 철저한 테스트가 필요합니다.<br>
Postman이나 Insomnia와 같은 도구를 사용하여 API 요청을 테스트하고, 응답을 확인할 수 있습니다.<br>
또한 디버깅 도구를 사용하여 문제가 발생한 부분을 신속하게 찾아낼 수 있습니다.

9. API 제한사항
각 API에는 제한사항이 있을 수 있습니다. 예를 들어, 호출 횟수 제한, 데이터 크기 제한, 특정 기능 사용 제한 등이 있습니다.<br>
이러한 제한사항을 이해하고 준수해야 합니다.

---
+ 작성자 : 주순태