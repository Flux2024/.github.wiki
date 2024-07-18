# 회원가입정책(FLUX-USER-RULE-001)


### 1. 회원가입 정책

<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>운영 정책</title>
    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }
        th, td {
            border: 1px solid black;
            padding: 8px;
            text-align: left;
        }
        th {
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>

<h2>운영 정책</h2>

<table>
    <thead>
        <tr>
            <th>정책코드</th>
            <th>정책명</th>
            <th>세부항목</th>
            <th>소개</th>
            <th>정책 정의</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="4">FLUX-USER-RULE-001</td>
            <td>회원가입 정책</td>
            <td>가입서 작성</td>
            <td>이름 작성 정책</td>
            <td>한글로 작성</td>
        </tr>
        <tr>
            <td>회원가입 정책</td>
            <td>가입서 작성</td>
            <td>아이디 생성 규칙</td>
            <td>1. 중복 확인 진행(필수 작성)<br>2. 영문, 숫자 조합으로 8 ~ 20자 이내로 작성</td>
        </tr>
        <tr>
            <td>회원가입 정책</td>
            <td>가입서 작성</td>
            <td>비밀번호 생성 규칙</td>
            <td>1. 8~20자 이내로 작성</td>
        </tr>
        <tr>
            <td>회원가입 정책</td>
            <td>가입서 작성</td>
            <td>이메일 작성 규칙</td>
            <td>1. 중복 확인 진행(필수 작성)</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-LOGIN-RULE-001</td>
            <td>로그인 정책</td>
            <td>비회원 로그인</td>
            <td>비회원 이용</td>
            <td>1. 비회원은 입찰 이용 불가능<br>
          		2. 비회원은 상품판매 이용 불가능<br>
              	3. 비회원은 댓글등록 이용 불가능 
          </td>
        </tr>
        <tr>
            <td>로그인 정책</td>
            <td>회원 로그인</td>
            <td>회원 입찰 이용</td>
            <td>
                사용자는 다음과 같은 사항 발생 시 일체의 권리를 주장할 수 없다.<br>
                1. 회원 가입 신청이나 회원정보 변경 시 타인의 정보를 사용하거나 허위 사실 기재<br>
                2. 다른 회원의 ID및 PWD를 도용
            </td>
        </tr>
      
      
        <tr>
            <td>FLUX-CHAN-RULE-001</td>
            <td>회원정보 변경 정책</td>
            <td>비밀번호 변경</td>
            <td>비밀번호 변경 규칙</td>
            <td>새 비밀번호와 확인 비밀번호는 일치해야 한다.</td>
        </tr>