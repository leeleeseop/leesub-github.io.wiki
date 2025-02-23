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
