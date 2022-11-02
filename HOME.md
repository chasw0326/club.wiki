# CLUB

## 회원가입

![image](https://user-images.githubusercontent.com/76390004/199516573-93db553a-97a1-493d-9b4a-cc1c6be05982.png)

회원 가입을 하는 기능입니다. 


## 로그인

![image](https://user-images.githubusercontent.com/76390004/199520604-08511c70-1e13-448b-ae12-be8882958936.png)


로그인 화면입니다.

## 메인화면

![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/76390004/199544811-0bc23309-a2ac-4d46-a2aa-afe116a06939.gif)

- 좌측
  - 스크롤을 하여 가입한 동아리들을 확인할 수 있습니다.
- 우측
  - 작은 아이콘으로 가입한 동아리들을 확인할 수 있습니다. 
    - 클릭시 동아리 페이지로 이동합니다.
  - 각 동아리들의 최근 소식들을 확인할 수 있습니다.
    - 클릭시 해당 포스트로 이동합니다.
## 동아리

![image](https://user-images.githubusercontent.com/76390004/199542694-36fb74d7-1267-418e-9103-49b0ae56c8ca.png)



PK값들은 no를 붙여서 구성했음
ex) Board의 PK는 bno, Reply의 PK는 rno
모든 테이블은 다대일 단방향으로 이루어져잇습니다.



## to Front
1. 로그인은 이메일로 할것 email, password json으로 보내주시길 [POST]
2. 비밀번호 변경은 oldPw, newPw, checkPw로 [POST]
3. 회원가입은 이메일 형식으로 하고 email, username, password, name 을 보내줄것 [POST]
username은 영어랑 숫자만 가능, 비밀번호는 8에서 20글자 사이의 대,소문자, 숫자, 특수기호를 모두 포함할것
위의 4개 json값은 모두 필수
4.댓글은 text값과 bno를 보내줘야함 text의 널값 혹은 공백은 허용하지 않음[POST]


## to Back
1. 가입신청, 수락 만들어주세요
가입신청버튼을 누르고 가입신청서를 보내면 동아리 관리자와, 운영진들만 관리페이지에서 수락이 가능하게...
동아리 관리자는 Club 엔티티에 컬럼으로 있고, 운영진들은 운영진-동아리 (다대일)관계로 있습니다.
클럽과 유저도 다대일 관계입니다. 