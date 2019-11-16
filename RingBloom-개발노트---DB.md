## DB 기본 구조

### t_board

+ `board_idx` : `PRIMARY_KEY` 글 번호
+ `title` : 제목
+ `content` : 내용
+ `hit_cnt` : 조회수
+ `created_datetime` : 작성시간
+ `creator_id` : 작성자
+ `updated_datetime` : 수정시간
+ `updater_id` : 수정자
+ `deleted_yn` : 삭제 여부

### t_file

+ `idx` : `PRIMARY_KEY` 일련번호
+ `board_idx` : `Foreign_KEY` 게시글 번호
+ `original_file_name` : 원본 파일 이름
+ `stored_file_path` : 파일 저장 경로
+ `file_size` : 파일 크기
+ `creator_id` : 작성자 아이디
+ `created_datetime` : 작성시간
+ `updater_id` : 수정자 아이디
+ `updated_datetime` : 수정시간
+ `deleted_yn` : 삭제 여부