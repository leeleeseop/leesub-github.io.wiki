# 1. Java설치 및 환경설정

## 1-1 JDK다운로드

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/%EC%9D%B4%EB%AF%B8%EC%A7%80%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%201.png)

## 1-2 기본설치

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%202.png)

## 1-3 환경변수

* JAVA_HOME 추가 시스템 환경변수 편집 > 고급 밑에 환경변수 시스템 변수 > 새로만들기
* 변수이름: JAVA_HOME
* 변수값: C:\Program Files\Java\jdk-17

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%203.png)

* PATH 수정
* %JAVA_HOME&bin 추가

## 1-4 실행확인
* cmd 실행
* java -vesion
* javac -version

https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%205.png

***

# 2. 자바코드 이해

## 2-1 클래스 선언

`public class Hello{}`

**public class Hello**: 클래스 선언 **Hello**: 클래스명 = **소스파일명(Hello.java)** 소스파일명과 이름이 일치해야한다

* public: 다른 패키지에서도 사용이 가능

* class: 객체를 생성하는 틀(설계도)

**{ }** 중괄호는 클래스 블록(클래스에 내용이 작성된다)

## 2-2 main() 메소드 선언

`public static void main(String[] args) {}`

**public static void main(String[] args) {}**: 자바 프로그램의 시작점으로 가장 먼저 호출되는 곳

* public: 접근제한자

* static: 별도의 객체생성없이 모든 객체와 공유가 가능

* void: 이 메소드가 아무 값도 반환하지 않음

* main: 메서드의 이름

* String[] args: 매개변수# 1. Java설치 및 환경설정

## 1-1 JDK다운로드

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/%EC%9D%B4%EB%AF%B8%EC%A7%80%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%201.png)

## 1-2 기본설치

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%202.png)

## 1-3 환경변수

* JAVA_HOME 추가 시스템 환경변수 편집 > 고급 밑에 환경변수 시스템 변수 > 새로만들기
* 변수이름: JAVA_HOME
* 변수값: C:\Program Files\Java\jdk-17

![](https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%203.png)

* PATH 수정
* %JAVA_HOME&bin 추가

## 1-4 실행확인
* cmd 실행
* java -vesion
* javac -version

https://github.com/leeleeseop/leesub-github.io/blob/main/%EA%B3%B5%EB%B6%80/Wiki/Java/Java%EC%84%A4%EC%B9%98%20%EB%B0%8F%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%EC%9D%98%205.png

***

# 2. 자바코드 이해

## 2-1 클래스 선언

`public class Hello{}`

**public class Hello**: 클래스 선언 **Hello**: 클래스명 = **소스파일명(Hello.java)** 소스파일명과 이름이 일치해야한다

* public: 다른 패키지에서도 사용이 가능

* class: 객체를 생성하는 틀(설계도)

**{ }** 중괄호는 클래스 블록(클래스에 내용이 작성된다)

## 2-2 main() 메소드 선언

`public static void main(String[] args) {}`

**public static void main(String[] args) {}**: 자바 프로그램의 시작점으로 가장 먼저 호출되는 곳

* public: 접근제한자

* static: 별도의 객체생성없이 모든 객체와 공유가 가능

* void: 이 메소드가 아무 값도 반환하지 않음

* main: 메서드의 이름

* String[] args: argument를 저장하는 매개변수

***

## 2-3 코드 주석
코드의 설명을 붙이는 기능 문자열("")안에는 작성하면 안된다

* 행 주석   |   //....    | //부터 행 끝까지 주석으로 처리

* 범위 주석 |   /*....*/  | /*와 */사이에 있는 내용은 모두 주석 처리

## 2-4 실행문과 세미콜론
실행문 끝에는 반시드 세미콜론(;)을 붙여야 한다

# 3. 자료형(Data Type)

## 3-1 기본자료형(Primitive Data Type): 데이터를 저장하기 위해 변수에 실제 값을 가지고 있음

- 숫자, 문자, 논리값 등

## 3-2 참조 자료형(Reference Data Type) : 데이터가 저장 된 메모리의 주소

- 클래스, 인터페이스, 배열, 열거타입 등

***

# 4. 변수와 타입 (Variable and Type)

## 4-1 변수(variable): 하나의 값을 저장할 수 있는 메모리 이름
- 자바의 변수는 한번 선언 된 타입의 값만 저장할 수 있다
- 정수형 변수에는 정수 값만 저장할 수 있고 문자형 변수에는 문자 값만 저장할 수 있다
- 변수 이름은 첫 번째 글자가 문자여야 하고 중간부터 문자, 숫자를 포함할 수 있다
- 변수명은 소문자로 시작해야 한다

`int score; // socre라는 이름의 정수형 변수 선언`

`socre = 90; // score라는 변수에 정수 값 90을 저장`

## 4-2 정수타입 (Integer Type)
소수점 없이 전체 숫자만 표현하며 정수, 실수, 논리저장 할수있는 데이터 타입

- 정수: byte, char, short, int, long

- 실수: float, double

- 논리(true/false): boolean

정수 타입의 메모리 크기

- byte: 1byte | 8bit

- short: 2byte | 16bit

- char: 2byte | 16bit

- int: 4byte | 32bit

- long: 8byte | 64bit

## 4-3 문자 타입 (character type)
char타입을 사용하여 하나의 문자를 표현하기 위한 데이터 타입 작은따옴표(')로 감싸주어야한다 

- char: 2byte | 16bit

***

## 4-4 실수타입(floating-point type)
소수점 이하의 값을 포함하는 숫자표현하는 데이터 타입

- float: 4byte | 32bit

- double: 8byte | 64bit

## 4-5 논리타입 (boolean type)
참(ture)/거짓(false)을 판단할때 사용

- boolean: 1byte | 1bit

`int x = 10;`

`boolean result = (x == 20); // 변수 x의 값이 20인가?`

`boolean result = (x != 20); // 변수 x의 값이 20아닌가?`

`boolean result = (x > 20); // 변수 x의 값이 20보다 큰가?`

***

## 4-6 문자열 타입(Type Conversion)
큰따옴표("")로 감싼 문자들을 문자열이라고 부르며 문자열을 변수에 저장하기 위해서는 String타입으로 사용해야 한다

`String str = "안녕하세요;`

## 4-7 타입변환
하나의 타입을 다른 타입으로 바꾸는 것을 타입변환 혹은 형변환이라고 한다

### 4-7-1 자동 타입변환(Promotion)
작은 크기의 데이터 타입을 큰 크기의 타입으로 자동 변환해 주는 기능 (예: int타입의 값이 long타입 변수에 저장 될때 자동으로 변환)

기본 타입을 허용 범위 순으로 나열

byte < short < char < int < long < float < double

byte타입의 값을 int타입으로 자동 변환 코드

`byte a = 10;`

`int b = a;  //자동 타입변환 됨`

정수타입이 실수 타입으로 대입될 경우에는 무조건 자동 타입 변환이 된다( 실수타입은 정수타입보다 더 크기 떄문)

`long a = 5000000000L;`

`float b = a; //5.0e9f로 저장`

`double c = a; //5.0e9로 저장`

char 타입의 경우 int타입으로 자동 변환되면 유니코드 값이 int에 대입된다

`char a = 'a';`

`int b = a; //97로 저장`

### 4-7-2 강제 타입변환(Casting)

큰 크기의 타입은 작은 크기의 타입으로 자동 타입 변환될 수 없어가지고 큰 타입을 작은 타입으로 쪼개어서 저장하는 것을 강제 타입변환이라고 한다

**int > byte**

int타입은 4byte의 크기를 가지고있지만 byte타입으로 변환하면 3byte는 삭제되고 10이 저장되어 있는 1byte값만 byte타입에 저장이 된다

`int a = 10;` 

`byte b = (byte)a; //강제 타입변환`

**long > int**
long타입은 int 타입보다 크기 때문에 (int)캐스팅을 해서 변환을 시켜야한다 

300을 갖고 있는 long타입 변수를 int타입으로 변환하면 앞에 4byte는 삭제되고 끝 4byte로 300을 저장할 수 있기 때문에 유지 할 수 있다

`long a = 300;`

`int b = (int) b; //캐스팅후 300이 그대로 유지` 