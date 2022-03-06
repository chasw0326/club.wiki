## common
PK값들은 no를 붙여서 구성했음
ex) Board의 PK는 bno, Reply의 PK는 rno

## to Front
1. 로그인은 이메일로 할것 email, password json으로 보내주시길 [POST]
2. 비밀번호 변경은 oldPw, newPw, checkPw로 [POST]
3. 회원가입은 이메일 형식으로 하고 email, username, password, name 을 보내줄것 [POST]
username은 영어랑 숫자만 가능, 비밀번호는 8에서 20글자 사이의 대,소문자, 숫자, 특수기호를 모두 포함할것
위의 4개 json값은 모두 필수
4.댓글은 text값과 bno를 보내줘야함 text의 널값 혹은 공백은 허용하지 않음[POST]


## to Back