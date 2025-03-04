# Java설치 및 환경설정
**1. JDK다운로드**

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/%EC%9D%B4%EB%AF%B8%EC%A7%80%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%201.png)

**2. 기본설치**

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%202.png)


**3. 환경변수**
* JAVA_HOME 추가
시스템 환경변수 편집 > 고급 밑에 환경변수
시스템 변수 > 새로만들기
* 변수이름: JAVA_HOME
* 변수값: C:\Program Files\Java\jdk-17

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%203.png)

* PATH 수정
* %JAVA_HOME&bin 추가

4. 실행 확인
* cmd 실행
* java -vesion
* javac -version

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%205.png)

***

# 코드용어 이해
- 자바 개발 도구(JDK: java Development Kit)
- 자바 실행 환경(JRE: Java Runtime Envlronment)
- `public class Hello`: 클래스선언, 클래스명 = 파일명 -> Hello.java
- `public static void main(String[] args)`: 메소드
- 주석(comment) 프로그램 설명을 붙인 것

***

# Java 데이터 처리

Java - 데이터 처리를 위한 컴퓨터 언어(내부) -> DB에 처리된 데이터를 넣는다. (외부)
내부 저장 - 변수
* 기본변수 - 숫자, 문자, 논리 : 값을 가지고 운영
byte - short - int - long / float - double / char / boolean

래퍼클래스
Byte - Short-Integer-Long / Character
* 참조형 변수 - 주소를 가지고 운영
static, new(*) ==> 생성자 - 클래스이름동일, 리턴타입이 없다.
배열 - 인덱스, 길이,-length
for( int i = 0; i < scores.length; i++) syseo(scores[i])

forlich
for(int score : scores) syso(score)

클래스 - 데이터 저장 - boardVO = boardDAO = Board : 변수가 주
pritvat 변수 , setter & getter, toString()

privat long no; private String title;

public long getNo(){return no;} public void setNo(long no) {[[this.no](http://this.no/)](http://this.no/) = no};

public long getTitle(){return title;} public void setTitle(long title) {this.title = title;}

클래스 구조 - 데이터를 처리할 목적 : 메서드가 주
: Main - BoardController - BoardList Service - BoardDAO

- Controller 구조 : 메뉴 선택 / 데이터 수집 - while(true){메뉴, 출럭, 메뉴 선택, 메뉴처리} 무한로프

***

# 연산자

### 부호/증감 연산자
+(피연산자): 피연산자의 부호 유지

-(피연산자): 피연산자의 부호 변경

### 산술 연산자
(피연산자) + (피연산자): 덧셈연산

(피연산자) - (피연산자): 뺼셈연산

(피연산자) * (피연산자): 곱셈연산

(피연산자) / (피연산자): 나눗셈연산

(피연산자) % (피연산자): 나눗셈의 나머지 연산 

### 비교 연산자
동등비교
* 피연산자1 == 피연산자2: 두 피연산자 값이 같은지 검사

* 피연산자1 != 피연산자2: 두 피연산자 값이 다른지 검사

크기비교
* 피연산자1 > 피연산자2: 피연산자1이 큰지 검사

* 피연산자1 >= 피연산자2: 피연산자1이 크거나 같은지 검사

* 피연산자1 < 피연산자2: 피연산자1이 작은지 검사

* 피연산자1 <= 피연산자2: 피연산자1이 작거나 같은지 검사

### 삼항 연산자

* 삼항연산자는 (피연산자 ? 피연산자 : 피연산자) 총 3개의 피연산자를 가진다.

***

# 조건문/반복문

### 조건문

* if문: 조건식이 true면 실행 / false면 실행하지 않는다

* else문: if문의 조건식이 false일때 실행

* else if문: if문의 조건에서 추가로 다른 조건으로 검사할때
 
* switch문: 변수의 값에 따라서 실행문이 결정이 된다

### 반복문

* for문: 똑같은 실행문을 반복적으로 실행해야 할 경우

* while문: 조건식이 true일 경우에 계속해서 반복 / false가 되면 반복을 멈추고 while문을 종료

* do-while문: 먼저 실행문을 실행후 실행결과 따라서 반복 실행할지 결정

* break문: for, while, do-while, switch문들을 종료할때 사용

***

# 참조타입

### 메모리 영역

* 메소드 영역: 클래스 정보, static변수, 변수정보, 메소드정보 등을 저장합니다.

* 힙 영역: new를 사용하여 객체를 만들때 저장

* 스택 영역: 기본 자료형을 생성할 떄 저장하는 공간으로, 변수나 정보들이 저장되는 영역

### 참조 타입 변수의 == != 연산

스택영역
* refVar1

* refVar2

* refVar3

힙 영역

* refVar1 = 객체1

* refVar2 = 객체2

* refVar3 = 객체2

연산 결과

* refVal1 == refVar2: false

* refVal1 != refVar2: true

* refVal2 == refVar3: true

* refVal2 != refVar3: false

### 문자열(String) 타입

* 문자열 비교: 두 문자열의 내용이 동일한지 아닌지를 확인하는 작업
