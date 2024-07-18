<h2>수공예품 경매 운영정책</h2>

<table>
    <thead>
        <tr>
            <th>정책코드</th>
            <th>정책명</th>
            <th>세부항목</th>
            <th>소개</th>
            <th>정책 정의</th>
            <th>예시</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="4">FLUX-AUCT-RULE-001</td>
            <td rowspan="4">회원가입 정책</td>
            <td>가입서 작성</td>
            <td>이름 작성 정책</td>
            <td>한글로 작성</td>
            <td>홍길동</td>
        </tr>
        <tr>
            <td>가입서 작성</td>
            <td>아이디 생성 규칙</td>
            <td>1. 중복 확인 진행(필수 작성)<br>2. 영문, 숫자 조합으로 8 ~ 20자 이내로 작성</td>
            <td>user1234</td>
        </tr>
        <tr>
            <td>가입서 작성</td>
            <td>비밀번호 생성 규칙</td>
            <td>1. 8~20자 이내로 작성</td>
            <td>password123</td>
        </tr>
        <tr>
            <td>가입서 작성</td>
            <td>이메일 작성 규칙</td>
            <td>1. 중복 확인 진행(필수 작성)</td>
            <td>example@gmail.com</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-002</td>
            <td rowspan="2">로그인 정책</td>
            <td>비회원 로그인</td>
            <td>비회원 경매 참여</td>
            <td>비회원은 경매 참여 불가능</td>
            <td>비회원 상태로는 경매에 입찰할 수 없습니다.</td>
        </tr>
        <tr>
            <td>회원 로그인</td>
            <td>회원 경매 참여</td>
            <td>
                사용자는 다음과 같은 사항 발생 시 일체의 권리를 주장할 수 없다.<br>
                1. 회원 가입 신청이나 회원정보 변경 시 타인의 정보를 사용하거나 허위 사실 기재<br>
                2. 다른 회원의 ID및 PWD를 도용
            </td>
            <td>다른 사람의 계정 정보를 이용해 로그인을 시도하면 제재를 받을 수 있습니다.</td>
        </tr>
        <tr>
            <td>FLUX-AUCT-RULE-003</td>
            <td>회원정보 변경 정책</td>
            <td>비밀번호 변경</td>
            <td>비밀번호 변경 규칙</td>
            <td>새 비밀번호와 확인 비밀번호는 일치해야 한다.</td>
            <td>새 비밀번호와 확인 비밀번호가 동일해야 변경이 가능합니다.</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-004</td>
            <td rowspan="2">경매 진행 정책</td>
            <td>경매 시작</td>
            <td>경매 시작 규칙</td>
            <td>경매는 정해진 시간에 시작한다.</td>
            <td>오전 10시에 경매가 시작됩니다.</td>
        </tr>
        <tr>
            <td>경매 종료</td>
            <td>경매 종료 규칙</td>
            <td>경매는 정해진 시간에 종료된다.</td>
            <td>오후 5시에 경매가 종료됩니다.</td>
        </tr>
        <tr>
            <td>FLUX-AUCT-RULE-005</td>
            <td>경매 참여 정책</td>
            <td>입찰</td>
            <td>입찰 규칙</td>
            <td>입찰자는 반드시 본인의 계정으로 참여해야 한다.</td>
            <td>본인의 계정이 아닌 다른 계정으로 입찰할 수 없습니다.</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-006</td>
            <td rowspan="2">경매 물품 정책</td>
            <td>물품 등록</td>
            <td>물품 등록 규칙</td>
            <td>회원은 자신의 수공예품을 판매하기 위해 물품을 등록할 수 있다.</td>
            <td>등록된 물품은 회원이 직접 작성한 설명과 함께 게시됩니다.</td>
        </tr>
        <tr>
            <td>물품 철회</td>
            <td>물품 철회 규칙</td>
            <td>경매 시작 전에는 물품을 철회할 수 있다.</td>
            <td>경매 시작 전까지 물품을 철회할 수 있습니다.</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-007</td>
            <td rowspan="2">경매 결과 정책</td>
            <td>낙찰</td>
            <td>낙찰 규칙</td>
            <td>최고 입찰자에게 낙찰된다.</td>
            <td>경매 종료 시 최고 입찰자에게 낙찰됩니다.</td>
        </tr>
        <tr>
            <td>미낙찰</td>
            <td>미낙찰 규칙</td>
            <td>입찰자가 없는 경우 미낙찰 처리된다.</td>
            <td>입찰자가 없는 경우 경매는 미낙찰로 처리됩니다.</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-008</td>
            <td rowspan="2">사용자 정책</td>
            <td>사용자 신고</td>
            <td>사용자 신고 규칙</td>
            <td>부정행위를 한 사용자는 신고할 수 있다.</td>
            <td>부정행위를 목격하면 신고할 수 있습니다.</td>
        </tr>
        <tr>
            <td>사용자 제재</td>
            <td>사용자 제재 규칙</td>
            <td>부정행위를 한 사용자는 제재될 수 있다.</td>
            <td>부정행위를 한 사용자는 계정 정지 등의 제재를 받을 수 있습니다.</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-009</td>
            <td rowspan="2">판매 정책</td>
            <td>판매 게시글 작성</td>
            <td>판매 게시글 작성 규칙</td>
            <td>회원은 자신의 수공예품을 판매하기 위해 게시글을 작성할 수 있다.</td>
            <td>게시글 제목: "손뜨개 스웨터 판매합니다"</td>
        </tr>
        <tr>
            <td>상품 설명 작성</td>
            <td>상품 설명 작성 규칙</td>
            <td>회원은 상품의 상세 설명을 작성해야 한다.</td>
            <td>예: "손뜨개로 만든 따뜻한 스웨터입니다. 사이즈는 프리사이즈입니다."</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-010</td>
            <td rowspan="2">경매 정책</td>
            <td>경매 시작가 설정</td>
            <td>경매 시작가 설정 규칙</td>
            <td>회원은 경매의 시작가를 설정할 수 있다.</td>
            <td>예: 시작가 10,000원</td>
        </tr>
        <tr>
            <td>즉시 구매가 설정</td>
            <td>즉시 구매가 설정 규칙</td>
            <td>회원은 경매의 즉시 구매가를 설정할 수 있다.</td>
            <td>예: 즉시 구매가 50,000원</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-011</td>
            <td rowspan="2">배송 정책</td>
            <td>배송비 설정</td>
            <td>배송비 설정 규칙</td>
            <td>회원은 배송비를 설정할 수 있다.</td>
            <td>예: 배송비 2,500원</td>
        </tr>
        <tr>
            <td>배송 방법 선택</td>
            <td>배송 방법 선택 규칙</td>
            <td>회원은 원하는 배송 방법을 선택할 수 있다.</td>
            <td>예: 택배, 직접 전달 등</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-012</td>
            <td rowspan="2">결제 정책</td>
            <td>결제 방법 선택</td>
            <td>결제 방법 선택 규칙</td>
            <td>회원은 다양한 결제 방법을 제공할 수 있다.</td>
            <td>예: 신용카드, 계좌이체, 페이팔 등</td>
        </tr>
        <tr>
            <td>결제 완료 확인</td>
            <td>결제 완료 확인 규칙</td>
            <td>회원은 구매자의 결제 완료를 확인해야 한다.</td>
            <td>결제가 완료되면, 판매자는 확인 후 상품을 발송합니다.</td>
        </tr>
        <tr>
            <td rowspan="2">FLUX-AUCT-RULE-013</td>
            <td rowspan="2">반품 및 환불 정책</td>
            <td>반품 요청</td>
            <td>반품 요청 규칙</td>
            <td>구매자는 상품 수령 후 일정 기간 내에 반품을 요청할 수 있다.</td>
            <td>상품 수령 후 7일 이내에 반품 요청이 가능합니다.</td>
        </tr>
        <tr>
            <td>환불 처리</td>
            <td>환불 처리 규칙</td>
            <td>판매자는 반품된 상품을 확인 후 환불을 진행해야 한다.</td>
            <td>반품된 상품을 확인 후 3일 이내에 환불이 처리됩니다.</td>
        </tr>
    </tbody>
</table>



<h2>수공예품 경매 사이트 권한 정책</h2>

<table>
    <thead>
        <tr>
            <th>정책코드</th>
            <th>정책명</th>
            <th>세부항목</th>
            <th>사용자</th>
            <th>보기</th>
            <th>수정</th>
            <th>삭제</th>
            <th>사용</th>
            <th>비고</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>FLUX-MEM-001</td>
            <td>회원가입</td>
            <td>회원 가입 하기</td>
            <td>회원</td>
            <td>O</td>
            <td>X</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 보기, 사용 가능</td>
        </tr>
        <tr>
            <td>FLUX-MEM-002</td>
            <td>로그인</td>
            <td>로그인 하기</td>
            <td>회원</td>
            <td>O</td>
            <td>X</td>
            <td>X</td>
            <td>O</td>
            <td>비회원은 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-MEM-003</td>
            <td>ID/PWD 찾기</td>
            <td>등록된 ID/PWD 찾기</td>
            <td>회원</td>
            <td>O</td>
            <td>X</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 보기, 사용 가능</td>
        </tr>
        <tr>
            <td>FLUX-MEM-004</td>
            <td>비밀번호 변경</td>
            <td>회원 비밀번호 변경</td>
            <td>회원</td>
            <td>O</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-ADM-001</td>
            <td>계정 삭제</td>
            <td>가입된 계정 삭제</td>
            <td>관리자</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>O</td>
            <td>회원은 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-ADM-002</td>
            <td>계정 조회</td>
            <td>가입된 회원들의 계정 조회</td>
            <td>관리자</td>
            <td>O</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>회원은 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-INFO-001</td>
            <td>마이페이지</td>
            <td>마이페이지 조회</td>
            <td>회원</td>
            <td>O</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-SHOP-001</td>
            <td>마켓</td>
            <td>마켓 물품 조회</td>
            <td>회원</td>
            <td>O</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 보기 가능, 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-AUCT-001</td>
            <td>경매 참여</td>
            <td>경매 참여</td>
            <td>회원</td>
            <td>O</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-AUCT-002</td>
            <td>경매 물품 등록</td>
            <td>물품 등록</td>
            <td>회원</td>
            <td>O</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-AUCT-003</td>
            <td>경매 결과</td>
            <td>낙찰 및 미낙찰</td>
            <td>회원</td>
            <td>O</td>
            <td>O</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-AUCT-004</td>
            <td>사용자 신고</td>
            <td>부정행위 신고</td>
            <td>회원</td>
            <td>O</td>
            <td>X</td>
            <td>X</td>
            <td>O</td>
            <td>비회원 사용 불가</td>
        </tr>
        <tr>
            <td>FLUX-AUCT-005</td>
            <td>사용자 제재</td>
            <td>부정행위 제재</td>
            <td>관리자</td>
            <td>O</td>
            <td>O</td>
            <td>O</td>
            <td>O</td>
            <td>회원은 사용 불가</td>
        </tr>
    </tbody>
</table>