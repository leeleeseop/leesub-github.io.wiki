# 처리항목
1. 리스트
- select no, title, writer, writeDate, hit from board order by no desc

2. 상세보기
- select no, title, content, writer, writeDate, hit from board where no =2

3. 등록
- insert into board(no, title, content, write, pw)
- values(board_seq.nextval, 'java란?', '프로그램', 'lee', '1111')

4. 수정
- update board set title='oracle', content = 'DB', writer = 'hong' where no = 2

5. 삭제
- delete from board where no = 2

- 데이터 베이스 구조 - 스키마
- 개념 스키마 - 사용자가 보는 데이터 구조
- 논리 스키마 - 개발자 보는 데이터 구조
- 물리 스키마 - DB보는 데이터 구조


# 제약조건 (key)
* 제약 조건: 데이터가 있는데 DB에 넣을 수 있는지 없는지 확인 절차를 작성 테이블에 지정. 테이블을 마들떄 정의해서 사용한다.

PK : primary key(주키 = 키) - uniqu & not null : 데이터가 반드시 있어야 하고 중복이
되면 안된다. 중복이 안되게 하기 위해서 스퀸스를 사용해야 한다ot 자동증가

NN : not null  - 데이터가 반드시 있어야 한다 - 필수 항목 <-> null: 기본 - is null : 조건  // null이면 연산 하거나 처리할수없다

UK : unique - 중복 불가 (핸드폰 번호, 이메일 주민등록번호 중복을 사용할수없으니깐 unique 를 붙여야함) (unique가 꼭필요한 경우)

FK : Forien Key (외래 키 =  외부 키 = 참조값) - 외부에 정해진 지정된 컬럼에 데이터가 존재해야한다. (다른 지정된 곳에 데이터가 있으면 집어넣을수있다)

CK :  Check - 조건을 지정해서 조건에 맞아야 한다.