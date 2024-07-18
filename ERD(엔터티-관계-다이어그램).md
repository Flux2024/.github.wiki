# ERD란 무엇일까?
> An Entity Relationship Diagram (ERD)는 시스템의 엔티티들이 무엇이 있는지 어떤 관계가 있는지를 나타내는 다이어그램입니다. 예를 들면 작가, 소설, 소비자 요소가 있다고 할 때 ER 다이어그램으로 다음과 같이 표현할 수 있습니다.

# ERD의 기본 요소
### 1. 엔터티(Entity)

> 엔터티는 데이터베이스에서 저장할 수 있는 정보의 객체를 말해요. 예를 들어, 학생, 교사, 과목 등이 엔터티가 될 수 있어요.
엔터티는 사각형으로 나타내고, 이름을 적어줍니다.
![](https://velog.velcdn.com/images/ppuding/post/f0f148e3-7ad2-48b4-aa71-c1e29b5f9000/image.png)


### 2. 속성(Attribute)

> 속성은 엔터티가 가지고 있는 정보를 말해요. 예를 들어, 학생 엔터티의 속성으로는 이름, 나이, 학년 등이 있을 수 있어요.
속성은 타원형으로 나타내고, 엔터티와 연결해줍니다.
![](https://velog.velcdn.com/images/ppuding/post/1b12a5d5-42e6-4228-89ef-5dad13108344/image.png)



### 3. 관계(Relationship)

> 관계는 두 개 이상의 엔터티 간의 연관성을 나타내요. 예를 들어, 학생이 수강하는 과목, 교사가 가르치는 과목 등이 관계에 해당해요.
관계는 마름모 형태로 나타내고, 관계의 이름을 적어줍니다.
![](https://velog.velcdn.com/images/ppuding/post/a1dd2b15-8618-4828-9463-da3a486333b8/image.png)
- Entity들을 연결하는 정보이다.
- relationship도 attribute를 가질 수 있다.
- 반드시 필요한 것은 두줄, null이 되어도 되는 것은 한줄로 표현한다.
- 1:1, 1:M, M:N의 관계로 나누어 진다.
> > 1:1(점선) - 1:1 비식별 관계
1:N(점선) - 1:N 비식별 관계
1:1(실선) - 1:1 식별 관계
1:N(실선) - 1:N 식별 관계
N:M(실선) - N:M 식별 관계 (N:M은 비식별 관계가 있을 수 없다.)
![](https://velog.velcdn.com/images/ppuding/post/3da4e1dc-53fa-4d44-a3ed-20ec7d4c011e/image.png)



## 키 제약 조건 표기법
> **1. PK (기본키):** 테이블의 PK는 구분을 해주기위해 구분선을 주거나 열쇠모양, 마름모 모양으로 표현하기도 합니다.
**2. NOT NULL :** null이 될 수 없는 제약조건이 있는 속성에는 추가로 표시를 해줍니다.( N, NN 으로 표현)
**3. FK(외래키) : **외래키 역시 열쇠모양으로 표시하고 매칭되는 엔티티에 연결해주면서 어떤 관계인지 표현해줍니다.
<img src = https://github.com/CSSAFTUDY/CS_STUDY/assets/90709751/09a88b61-edec-4bce-8168-4ebd0971fd79>
<출처 : [parksegun.log](https://velog.io/@parksegun/DB-ERD-%EA%B4%80%EB%A0%A8%EC%9E%91%EC%84%B1%EC%A4%91)>


# 식별자(Identifier)와 비식별자(Non-identifier)

데이터베이스 설계에서 식별자와 비식별자는 매우 중요한 개념입니다.

## 식별자(Identifier)

**식별자(Identifier)**는 데이터베이스 내에서 각 레코드를 고유하게 식별하는 데 사용되는 속성 또는 속성들의 조합을 의미합니다. 주로 **기본 키(Primary Key)**가 식별자의 역할을 합니다.

### 예시

1. **학생(Student) 테이블**
   - `student_id` (Primary Key): 각 학생을 고유하게 식별하는 번호

2. **과목(Course) 테이블**
   - `course_id` (Primary Key): 각 과목을 고유하게 식별하는 번호

3. **교사(Teacher) 테이블**
   - `teacher_id` (Primary Key): 각 교사를 고유하게 식별하는 번호

## 비식별자(Non-identifier)

**비식별자(Non-identifier)**는 데이터베이스 내에서 고유하게 식별되지 않는 속성을 의미합니다. 이는 식별자와는 달리 각 레코드를 고유하게 식별하지 않으며, 일반적으로 설명적인 정보를 제공합니다.

### 예시

1. **학생(Student) 테이블**
   - `name`: 학생의 이름
   - `age`: 학생의 나이

2. **과목(Course) 테이블**
   - `course_name`: 과목의 이름

3. **교사(Teacher) 테이블**
   - `name`: 교사의 이름

## 예시를 통한 이해

다음은 `Student` 테이블의 예시입니다.

| student_id | name       | age |
|------------|------------|-----|
| 1          | John Doe   | 20  |
| 2          | Jane Smith | 22  |
| 3          | Alice Lee  | 19  |

여기서 `student_id`는 각 학생을 고유하게 식별하는 식별자입니다. 반면 `name`과 `age`는 비식별자입니다. 이름과 나이는 학생을 설명하는 정보이지만, 이들만으로는 학생을 고유하게 식별할 수 없습니다.

## 식별자와 비식별자의 중요성

- **식별자**는 데이터의 무결성을 유지하고, 중복을 방지하며, 각 레코드를 고유하게 식별하는 데 필수적입니다.
- **비식별자**는 레코드에 대한 추가적인 정보를 제공하지만, 고유성을 보장하지는 않습니다.


## <ERD 예시>
<img src = "https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F9Ah4J%2FbtrgdF1AQgl%2FT4TXTchZvNK2mMskxBbVek%2Fimg.png">

<출처 : [코딩이야기 by Fansor](https://fansor.tistory.com/18)>

--- 

+ 작성자 : 강형석