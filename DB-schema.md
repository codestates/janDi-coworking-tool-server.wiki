DB SCHEMA
=============
DB Table 구성 및 Association 
-------------

![](https://postfiles.pstatic.net/MjAyMDExMTlfMjkz/MDAxNjA1NzU4MTMyNzA5.3Bn9UiotGRwF_AiYCkZ-2lGokHL42vOgvkPeYagAx88g.vlq313l6EAstYjXHrknwEoF9gQQjuuR7zflOwLp-Taog.PNG.geonkim88/image.png?type=w773)

Table별 Data 구성  
-------------
1. USERS TABLE
* email : 사용자 이메일 (사용자 ID로 사용)
* userName : 사용자 이름
* password : 비밀번호 (암호화하여 DB에 저장)
2. PROJECTS TABLE
* projectName : 프로젝트 이름
* adminUserId : 해당 프로젝트의 관리자의 사용자 ID (users table의 primary key)
3. TODOLISTS TABLE
* body : TO DO LIST의 내용
* projectId : TO DO LIST가 해당 되는 프로젝트의 ID (projects table의 primary key)
* userId : TO DO LIST를 작성한 사용자의 ID (users table의 primary key)
* IsChecked : TO DO LIST가 완료 되었는지 여부 (Boolean)
4. USERS_PROJECTS TABLE
* 어떤 사용자가 어떤 프로젝트에 관여 되어 있는지 확인 하기 위해 생성된 JOIN TABLE (사용자:프로젝트는 N:M 관계)