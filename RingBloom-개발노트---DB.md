## DB 기본 구조

### t_board

+ `board_idx` : `PRIMARY_KEY` 글 번호
+ `title` : 제목
+ `contents` : 내용
+ `hit_cnt` : 조회수
+ `created_datetime` : 작성시간
+ `creator_id` : 작성자
+ `updated_datetime` : 수정시간
+ `updater_id` : 수정자
+ `deleted_yn` : 삭제 여부

### t_comment

+ `reply_idx` : `PRIMARY_KEY` 댓글 번호
+ `board_idx` : 게시글 번호
+ `creator_id` : 작성자
+ `contents` : 댓글내용
+ `created_datetime` : 작성시간
+ + `updated_datetime` : 수정시간

### t_file

+ `idx` : `PRIMARY_KEY` 일련번호
+ `board_idx` : `FOREIGN_KEY` 게시글 번호
+ `original_file_name` : 원본 파일 이름
+ `stored_file_path` : 파일 저장 경로
+ `file_size` : 파일 크기
+ `creator_id` : 작성자 아이디
+ `created_datetime` : 작성시간
+ `updater_id` : 수정자 아이디
+ `updated_datetime` : 수정시간
+ `deleted_yn` : 삭제 여부

### t_user

+ `pid` : `PRIMARY_KEY` 사용자 고유번호
+ `nickname` : 닉네임
+ `email` : 이메일
+ `password` : 패스워드
+ `op1` : 패스워드 질문1
+ `op2` : 패스워드 질문2
+ `answer1` : 패스워드 답변1
+ `answer2` : 패스워드 답변2
+ `token` : 토큰