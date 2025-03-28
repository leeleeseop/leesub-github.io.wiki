# 1. 웹 표준 기술

* **HTML5**: 웹 페이지 구성
* **CSS3**: 스타일 적용
* **JavaScript**: 사용자의 반응을 처리

# 2. 웹 페이지 기본 구조

## 2-1 HTML 기본구조

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>기본문서</title>
</head>
<body>

</body>
</html>
```
`<!DOCTYEPE html>`: 현재 문서가 HTML5언어로 작성한 웹 문서

`<html>~</html>`: 웹 문서의 시작과 끝을 나타내는 태그

`<head>~</head>`: 문서의 정보를 입력하는 부분

`<body>~<body>`: 화면에 보여주는 내용들을 담드는 부분


## 2-2 태그와 요소

태그란 HTML의 구조와 역할을 구분하기 위한 마크업언어

`<h1>`에서 h1은 태그이름

`<h1>`는 시작태그

`</h1>`은 종료태그

`<h1>Hello</h1>`전체는 요소

**내용을 넣을 수 있는 요소**
```
<h1>Hello</h1>
<p>HTML5</p>
```

**내용을 넣을 수 없는 요소**
```
<img>
<br>
<hr>
```

## 2-3 속성

속성은 태그에 정보를 추가

`<h1 title="header">Hello</h1>`

`title`: 속성이름

`header`: 속성값

## 2-4 주석

프로그램의 실행에 미치지않는 코드에 설명을 추가하는 코드 

` <!-- 주석 -->`

```
<!-- h1 태그-->
<h1>hello html</h1>
```

## 2-5 디버그(오류나 버그 잡기)

오류를 잡기 위해서는 크롬에 들어가서 킨 후 F12를 누르면 **Console**탭으로 이동하면 오류를 확인

# 3. HTML의 기본태그

태그에서는 **글자태그** **목록태그** **테이블 태그** **미디어 태그**로 나뉘어집니다.

## 3-1 글자태그

HTML에서 글자를 입력하거나 표현하는데 사용 

### 3-1-1 제목태그(h태그)
제목를 나타내는 크기 h태그로 불리며 h1~h6까지 제목의 크기가 달라진다
```
<h1>제목태그<h1> <!-- 첫 번째로 큰 제목 -->
<h2>제목태그<h2> <!-- 두 번째로 큰 제목 -->
<h3>제목태그<h3> <!-- 세 번째로 큰 제목 -->
<h4>제목태그<h4> <!-- 네 번째로 큰 제목 -->
<h5>제목태그<h5> <!-- 다섯 번째로 큰 제목 -->
<h6>제목태그<h6> <!-- 여섯 번째로 큰 제목 -->
```

### 3-1-2 문단태그 (p태그)
긴글의 내용을 작성할 떄 사용하는 태그

```
<P>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent ligula ligula, accumsan eu dolor eu, aliquet viverra sem. Nulla facilisi. Proin dapibus massa eget tempus volutpat. Pellentesque scelerisque, est nec rhoncus tincidunt, enim arcu aliquam ipsum, at interdum lectus ipsum in dui. Etiam efficitur facilis.</p>
```

### 3-1-3 줄 바꿈 태그(br태그)
p태그에서는 내용의 줄을 바꿀수 없어가지고 줄을 바꾸고 싶은 쪽에 br태그를 넣어서 사용

```
<P>Lorem ipsum dolor sit amet, consectetur adipiscing elit.<br>
 Praesent ligula ligula, accumsan eu dolor eu, aliquet<br>
 viverra sem. Nulla facilisi. Proin dapibus massa eget.<br>.
</p>
```

### 3-1-4 강조 태그 (b태그 strong태그 em태그)
중요한 내용을 강조하기 위한 태그

```
<P><b>Lorem ipsum dolor<b> sit amet, consectetur adipiscing elit.<br>
   <strong>Praesent ligula ligula,<strong> accumsan eu dolor eu, aliquet<br>
   <em>viverra sem. Nulla facilisi.<em> Proin dapibus massa eget.<br>.
</p>
```

### 3-1-5 hr태그
내용의 글을 나눠주고 선을 넣어주는 태그

```
<P>Lorem ipsum dolor sit amet, consectetur adipiscing elit.
   <hr>
   Praesent ligula ligula, accumsan eu dolor eu, aliquet
   viverra sem. Nulla facilisi. Proin dapibus massa eget..
</p>
```

### 3-1-6 span태그
내용의 특정 글의 스타일을 넣어줄때

<P>Lorem ipsum dolor sit <span style="color: red;">amet, consectetur adipiscing</span> elit.
   Praesent ligula ligula, accumsan eu dolor eu, aliquet
   viverra sem. Nulla facilisi. Proin dapibus massa eget..
</p>
