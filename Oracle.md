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