# JWT란?
> JWT(JSON Web Token)는 JSON 객체를 사용하여 두 개체 간에 정보를 안전하게 전송하기 위한 개방형 표준(RFC 7519)입니다. <br>
> 주로 인증 및 정보 교환에 사용됩니다. <br>
> JWT는 세 부분으로 구성됩니다: 헤더(Header), 페이로드(Payload), 서명(Signature).

# JWT의 구조
> JWT는 마침표(.)로 구분된 세 부분으로 구성됩니다

+ 헤더(Header)
+ 페이로드(Payload)
+ 서명(Signature)

### 1. 헤더(Header)
헤더는 JWT의 타입과 사용된 해싱 알고리즘을 지정합니다.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### 2. 페이로드(Payload)
페이로드에는 클레임(claim)이 포함됩니다. 클레임은 엔터티(일반적으로 사용자)에 대한 진술입니다. <br>
표준 클레임 세트, 공개 클레임 및 비공개 클레임이 있습니다.

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022
}
```

### 3. 서명(Signature)
서명은 헤더, 페이로드, 비밀 키를 사용하여 생성됩니다. 서명은 토큰의 무결성을 확인하고 신뢰성을 보장합니다.

```java
import java.util.Base64;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public class JwtSignatureExample {
    public static void main(String[] args) throws Exception {
        // 헤더와 페이로드
        String header = "{\"alg\":\"HS256\",\"typ\":\"JWT\"}";
        String payload = "{\"sub\":\"1234567890\",\"name\":\"John Doe\",\"iat\":1516239022}";

        // Base64 URL 인코딩
        String encodedHeader = Base64.getUrlEncoder().withoutPadding().encodeToString(header.getBytes());
        String encodedPayload = Base64.getUrlEncoder().withoutPadding().encodeToString(payload.getBytes());

        // 인코딩된 헤더와 페이로드 결합
        String signatureBase = encodedHeader + "." + encodedPayload;

        // 비밀 키
        String secret = "your-256-bit-secret";

        // HMAC SHA-256 알고리즘을 사용하여 서명 생성
        Mac sha256Hmac = Mac.getInstance("HmacSHA256");
        SecretKeySpec secretKey = new SecretKeySpec(secret.getBytes(), "HmacSHA256");
        sha256Hmac.init(secretKey);
        
        byte[] signedBytes = sha256Hmac.doFinal(signatureBase.getBytes());
        String signature = Base64.getUrlEncoder().withoutPadding().encodeToString(signedBytes);

        // 최종 JWT 토큰
        String jwtToken = signatureBase + "." + signature;
        System.out.println("JWT Token: " + jwtToken);
    }
}
```

# JWT의 사용 예시

### 1. 인증
서버는 사용자가 로그인할 때 JWT를 생성하고 클라이언트에게 반환합니다. <br>
클라이언트는 이후 요청에 JWT를 포함하여 서버에 인증을 시도합니다.

### 2. 정보교환
JWT는 클레임을 안전하게 전달하는데 사용됩니다. <br>
서명된 JWT는 클레임이 조작되지 않았음을 보장합니다.

# JWT 생성 및 검증

### 1. JWT 생성
JWT는 서버에서 생성되며, 사용자에게 발급됩니다.

```java
import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;

public class JwtExample {
    public static void main(String[] args) {
        // 비밀 키 설정
        String secret = "your-256-bit-secret";

        // 알고리즘 설정
        Algorithm algorithm = Algorithm.HMAC256(secret);

        // JWT 생성
        String token = JWT.create()
            .withIssuer("auth0")
            .sign(algorithm);

        System.out.println(token);
    }
}
```

### 2. JWT 검증
서버는 클라이언트로부터 받은 JWT를 검증하여 사용자 인증을 수행합니다.

```java
import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;
import com.auth0.jwt.interfaces.DecodedJWT;
import com.auth0.jwt.interfaces.JWTVerifier;

public class JwtExample {
    public static void main(String[] args) {
        // 비밀 키 설정
        String secret = "your-256-bit-secret";

        // 알고리즘 설정
        Algorithm algorithm = Algorithm.HMAC256(secret);

        // JWT 검증
        JWTVerifier verifier = JWT.require(algorithm)
            .withIssuer("auth0")
            .build(); //Reusable verifier instance

        String token = "your.jwt.token.here";
        DecodedJWT jwt = verifier.verify(token);

        System.out.println(jwt.getIssuer());
    }
}
```

### 코드 설명
+ Algorithm.HMAC256(secret): HMAC SHA-256 알고리즘을 사용하여 서명을 생성합니다.
+ JWT.create(): JWT 생성 빌더를 초기화합니다.
+ withIssuer("auth0"): 발행자(issuer)를 설정합니다.
+ sign(algorithm): 설정된 알고리즘을 사용하여 JWT를 서명합니다.
+ JWT.require(algorithm).withIssuer("auth0").build(): JWT 검증기를 생성합니다.
+ verifier.verify(token): 토큰을 검증하고, 검증된 JWT 객체를 반환합니다.

# 보안 고려사항

### 1. 비밀 키 관리
비밀 키는 안전하게 저장되고 관리되어야 합니다. 키가 유출되면 토큰이 위변조될 수 있습니다.

### 2. 토큰 만료
```json
{
  "exp": 1516239022
}
```

# JWT의 장단점

### 1. 장점
+ 자체 포함: JWT는 필요한 모든 정보를 자체적으로 포함하고 있습니다.
+ 경량: URL-safe로, HTTP 헤더를 통해 쉽게 전송 가능합니다.
+ 확장성: 다양한 클레임을 포함할 수 있어 확장성이 좋습니다.

### 2. 단점
+ 크기: 자체 포함 특성 때문에 토큰의 크기가 커질 수 있습니다.
+ 서명 검증: 비대칭 암호화를 사용하지 않으면 비밀 키가 노출될 위험이 있습니다.

# 결론
> JWT는 간단하고 효율적인 인증 및 정보 교환 수단을 제공합니다. <br>
> 적절한 보안 조치를 취하면 매우 강력한 도구가 될 수 있습니다. <br>
> 이를 통해 시스템 간의 신뢰할 수 있는 데이터 전송이 가능합니다.

---

+ 작성자 : 주순태