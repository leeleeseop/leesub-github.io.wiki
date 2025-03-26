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

# 1. 자료형(Data Type)

## 1-1. 기본자료형(Primitive Data Type) : 데이터를 저장하기 위해 변수에 실제 값을 가지고 있음

- 숫자, 문자, 논리값 등

## 1-2. 참조 자료형(Reference Data Type) : 데이터가 저장 된 메모리의 주소

- 클래스, 인터페이스, 배열, 열거타입 등

***

# 2. 변수선언

### 변수(variable) = 하나의 값을 저장할수 있는 메모리 이름
- 자바의 변수는 한번 선언 된 타입의 값만 저장할 수 있
- 정수형 변수에는 정수 값만 저장할 수 있고 문자혀 변수에는 문자 값만 저장할 수 있다

`int score;` : 변수선언 : score라는 이름의 정수형 변수를 선언

`score = 90;` : 값 대입 : score라는 변수에 정수 값 90을 저장

***

# 3. 정수 타입

자바는 정수, 실수, 논리값을 저장할 수 있는 기본타입이 있다

**정수** : byte, char, short, int, long

**실수** : float, double

**논리(true/false)** : boolean

정수 타입의 메모리 크기

**byte** : 1byte | 8bit

**short** : 2byte | 16bit

**int** : 4byte | 32bit

**long** : 8byte | 64bit

***

# 4. 문자 타입

하나의 문자를 작은따옴표(')로 감싸 주어야 한다. (")쌍따옴표를 사용하면 에러

**char** : 2byte | 16bit

***

# 5. 실수 타입

실수타입에는 float과 double을 표현하는 타입

**float** : 4byte | 32bit

**double** : 8byte | 64bit

***

# 6. 논리 타입

참(true) 또는 거짓(false)을 표현하는 타입

**boolean** : 1byte | 1bit

`int x = 10;`

 `boolean result = (x == 20);` : 변수 x의 값이 20인가?

 `boolean result = (x != 20);` : 변수 x의 값이 20이 아닌가?

 `boolean result = (x > 20);` : 변수 x의 값이 20보다 큰가?

***

# 7. 문자열 타입

문자열에서는 큰따옴표(")로 감싼 문자들을 문자열이라고 부르며 타입은 String타입을 사용한다

`String var1 = "안녕하세요";`

> 이스케이프 문자
\" | "문자포함 Java설치 및 환경설정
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

# 1. 자료형(Data Type)

## 1-1. 기본자료형(Primitive Data Type) : 데이터를 저장하기 위해 변수에 실제 값을 가지고 있음

- 숫자, 문자, 논리값 등

## 1-2. 참조 자료형(Reference Data Type) : 데이터가 저장 된 메모리의 주소

- 클래스, 인터페이스, 배열, 열거타입 등

***

# 2. 변수선언과 타입

### 변수(variable) = 하나의 값을 저장할수 있는 메모리 이름
- 자바의 변수는 한번 선언 된 타입의 값만 저장할 수 있
- 정수형 변수에는 정수 값만 저장할 수 있고 문자혀 변수에는 문자 값만 저장할 수 있다

`int score;` : 변수선언 : score라는 이름의 정수형 변수를 선언

`score = 90;` : 값 대입 : score라는 변수에 정수 값 90을 저장

***

## 2-1. 정수 타입

자바는 정수, 실수, 논리값을 저장할 수 있는 기본타입이 있다

**정수** : byte, char, short, int, long

**실수** : float, double

**논리(true/false)** : boolean

정수 타입의 메모리 크기

**byte** : 1byte | 8bit

**short** : 2byte | 16bit

**int** : 4byte | 32bit

**long** : 8byte | 64bit

***

## 2-2. 문자 타입

하나의 문자를 작은따옴표(')로 감싸 주어야 한다. (")쌍따옴표를 사용하면 에러

**char** : 2byte | 16bit

***

## 2-3. 실수 타입

실수타입에는 float과 double을 표현하는 타입

**float** : 4byte | 32bit

**double** : 8byte | 64bit

***

## 2-4. 논리 타입

참(true) 또는 거짓(false)을 표현하는 타입

**boolean** : 1byte | 1bit

`int x = 10;`

 `boolean result = (x == 20);` : 변수 x의 값이 20인가?

 `boolean result = (x != 20);` : 변수 x의 값이 20이 아닌가?

 `boolean result = (x > 20);` : 변수 x의 값이 20보다 큰가?

***

## 2-5. 문자열 타입

문자열에서는 큰따옴표(")로 감싼 문자들을 문자열이라고 부르며 타입은 String타입을 사용한다

`String var1 = "안녕하세요";`

> 이스케이프 문자(escape character): \(역슬래쉬)를 사용하여 문자출력을 제어하는 문
\n : 줄 바꿈

\t : 탭만큼 띄움

## 2-6. 자동 타입변환 Java설치 및 환경설정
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

# 1. 자료형(Data Type)

## 1-1. 기본자료형(Primitive Data Type) : 데이터를 저장하기 위해 변수에 실제 값을 가지고 있음

- 숫자, 문자, 논리값 등

## 1-2. 참조 자료형(Reference Data Type) : 데이터가 저장 된 메모리의 주소

- 클래스, 인터페이스, 배열, 열거타입 등

***

# 2. 변수선언

### 변수(variable) = 하나의 값을 저장할수 있는 메모리 이름
- 자바의 변수는 한번 선언 된 타입의 값만 저장할 수 있
- 정수형 변수에는 정수 값만 저장할 수 있고 문자혀 변수에는 문자 값만 저장할 수 있다

`int score;` : 변수선언 : score라는 이름의 정수형 변수를 선언

`score = 90;` : 값 대입 : score라는 변수에 정수 값 90을 저장

***

# 3. 정수 타입

자바는 정수, 실수, 논리값을 저장할 수 있는 기본타입이 있다

**정수** : byte, char, short, int, long

**실수** : float, double

**논리(true/false)** : boolean

정수 타입의 메모리 크기

**byte** : 1byte | 8bit

**short** : 2byte | 16bit

**int** : 4byte | 32bit

**long** : 8byte | 64bit

***

# 4. 문자 타입

하나의 문자를 작은따옴표(')로 감싸 주어야 한다. (")쌍따옴표를 사용하면 에러

**char** : 2byte | 16bit

***

# 5. 실수 타입

실수타입에는 float과 double을 표현하는 타입

**float** : 4byte | 32bit

**double** : 8byte | 64bit

***

# 6. 논리 타입

참(true) 또는 거짓(false)을 표현하는 타입

**boolean** : 1byte | 1bit

`int x = 10;`

 `boolean result = (x == 20);` : 변수 x의 값이 20인가?

 `boolean result = (x != 20);` : 변수 x의 값이 20이 아닌가?

 `boolean result = (x > 20);` : 변수 x의 값이 20보다 큰가?

***

# 7. 문자열 타입

문자열에서는 큰따옴표(")로 감싼 문자들을 문자열이라고 부르며 타입은 String타입을 사용한다

`String var1 = "안녕하세요";`

> 이스케이프 문자
\" | "문자포함 Java설치 및 환경설정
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

# 1. 자료형(Data Type)

## 1-1. 기본자료형(Primitive Data Type) : 데이터를 저장하기 위해 변수에 실제 값을 가지고 있음

- 숫자, 문자, 논리값 등

## 1-2. 참조 자료형(Reference Data Type) : 데이터가 저장 된 메모리의 주소

- 클래스, 인터페이스, 배열, 열거타입 등

***

# 2. 변수선언과 타입

### 변수(variable) = 하나의 값을 저장할수 있는 메모리 이름
- 자바의 변수는 한번 선언 된 타입의 값만 저장할 수 있
- 정수형 변수에는 정수 값만 저장할 수 있고 문자혀 변수에는 문자 값만 저장할 수 있다

`int score;` : 변수선언 : score라는 이름의 정수형 변수를 선언

`score = 90;` : 값 대입 : score라는 변수에 정수 값 90을 저장

***

## 2-1. 정수 타입

자바는 정수, 실수, 논리값을 저장할 수 있는 기본타입이 있다

**정수** : byte, char, short, int, long

**실수** : float, double

**논리(true/false)** : boolean

정수 타입의 메모리 크기

**byte** : 1byte | 8bit

**short** : 2byte | 16bit

**int** : 4byte | 32bit

**long** : 8byte | 64bit

***

## 2-2. 문자 타입

하나의 문자를 작은따옴표(')로 감싸 주어야 한다. (")쌍따옴표를 사용하면 에러

**char** : 2byte | 16bit

***

## 2-3. 실수 타입

실수타입에는 float과 double을 표현하는 타입

**float** : 4byte | 32bit

**double** : 8byte | 64bit

***

## 2-4. 논리 타입

참(true) 또는 거짓(false)을 표현하는 타입

**boolean** : 1byte | 1bit

`int x = 10;`

 `boolean result = (x == 20);` : 변수 x의 값이 20인가?

 `boolean result = (x != 20);` : 변수 x의 값이 20이 아닌가?

 `boolean result = (x > 20);` : 변수 x의 값이 20보다 큰가?

***

## 2-5. 문자열 타입

문자열에서는 큰따옴표(")로 감싼 문자들을 문자열이라고 부르며 타입은 String타입을 사용한다

`String var1 = "안녕하세요";`

> 이스케이프 문자(escape character): \(역슬래쉬)를 사용하여 문자출력을 제어하는 문
\n : 줄 바꿈

\t : 탭만큼 띄움

## 2-6. 타입변환(Type Conversion)
하나의 타입을 다른 타입으로 바꾸는 것을 타입변환 혹은 형변환이라고 한다

### 2-6-1 자동 타입변환(Promotion)
작은 크기의 데이터 타입을 큰 크기의 타입으로 자동 변환해 주는 기능 (예: int타입의 값이 long타입 변수에 저장 될때 자동으로 변환)

기본 타입을 허용 범위 순으로 나열

`byte < short < char < int < long < float < double`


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

### 2-6-2 강제 타입변환(Casting)

큰 크기의 타입은 작은 크기의 타입으로 자동 타입 변환될 수 없어가지고 큰 타입을 작은 타입으로 쪼개어서 저장하는 것을 강제 타입변환이라고 한다

**int > byte**

int타입은 4byte의 크기를 가지고있지만 byte타입으로 변환하면 3byte는 삭제되고 10이 저장되어 있는 1byte값만 byte타입에 저장이 된다

`int a = 10;` 

`byte b = (byte)a; //강제 타입변환`

**long > int**
