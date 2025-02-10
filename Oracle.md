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

# 게시판 데이터 정렬과 날짜 변환
`to_char(writeDate, 'yyyy-mm-dd') as writeDate,hit from board`
writedate 의 타입 date
to_char - char 타입
writeDate - char 타입

asc 하면 no가 밑으로

# WHERE절 최적화, 인덱스 생성 기준 및 데이터 처리 개념

# 오류
ORA-1861 : 리터럴이 형식 문자열과 일치하지 않음
날짜 즉 date 타입을 String형식으러 넣으려 하거나 date형식과 String형식을 비교 하려고 할때 발생하는 에러

ORA-01821 : 날짜 형식이 올바르지 않음
TO_CHAR 사용시 문자열 포맷이 잘못되면 발생하는 에러

ORA-00917 : 누락된 콤마

ORA-00984 : 열을 사용할 수 없습니다

ORA-02290: check constraint violated(제약조건 위반)
`ORA-02290: check constraint violated(제약조건 위반)
card_status VARCHAR2(20) DEFAULT '정상' NOT NULL CONSTRAINT chk_card_status CHECK (card_status IN ('활성', '정지', '해지')),`
테이블에서 '활성' 이라고 작성을 해야하는데 '정상'으로 작성하여 오류 발생

ORA-00904 : 부적합한 식별자 (입력된 열 이름이 누락되었거나 잘못 되었을 경우)