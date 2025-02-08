1. 리스트
select no, title, writer, writedate, hit from board order by no desc

2. 상세보기
select no, title, content, writer, writeDate, hit from board where no=2

3. 등록
insert into board(no, title, content, write, pw)
values(board_seq.nextval, 'java', '프로그램', 'lee', '1111')

4. 수정
update board set title='Oracle', content='DB', writer="hong' where no=2

5. 삭제
delete from board where no=2

데이터베이스 - 스키마
개념 스키마 - 스키마
논리 스키마 - 개발자 보는 데이터 구조
물리 스키마 - DB보는 데이터 구조
commit rollback를 안하면 다른 사용자가 사용하지 못함

게시판을 고치고 있으면 다른사람을 작업을 못함 commit 작업이 끝났다 rollback