# API 설계

회원관리	회원가입	post	/users	{
"name": "String",
"nickname": "String",
"password": "String",
"email": "String",
"address1": "String",
"address2": "String"
}	{
"result": "joi(유효성검사)에 맞는 error값",
"result": "success"
}
	회원 id 중복체크	get	/users/dupulicate-check/id/{ID}	/users/dupulicate-check/{ID}	status: 200
	회원 아이디 찾기	get	/users/id?email=email&name=name	{
"email": "String",
"name": "String"
}	{
"ID": "String"
}
	회원 이메일 중복 체크	get	/users/dupulicate-check/email/{email}		status: 200
	회원 password 임시 발급	post	/users/temp-password	{
    "nickname": "String",
    "email": "String"
}	status:200
	회원 관심 카테고리 추가	post	/users/category	{
"category":["category_id","category_id","category_id"]}	
	회원정보 수정	put	/users/{user_id}	{
"email": "String",
"password": "String",
"address1": "String",
"address2": "String",
"category":["category_id","category_id","category_id"]//없애도 될지 질문 할 것
}	status:200
	회원 로그아웃	delete	/users/logout	status:200	jwt 삭제
챌린지	챌린지 찾기	get	/challenge?type=category&category=category	쿼리 dsl 공부후 수정	{    "team-list":[        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        },        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        }....    ]}
		get	/challenge?type=address&address1=address1&address2=address2	쿼리 dsl 공부후 수정	{    "team-list":[        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        },        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        }....    ]}
		get	/challenge?type=keyword&keyword=keyword	쿼리 dsl 공부후 수정	{    "team-list":[        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        },        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        }....    ]}
	내가 참여중인 챌린지 조회	get	/challenges		{    "team-list":[        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        },        {            "team_name": "String",            "limit": int,            "address1": "String",            "addreess2": "String",            "created_at": date        }....    ]}
	챌린지 생성	post 	/challenges	{
”user_id”:int,
”is_owner”: “Y”,
"team_name":"String",
"limit": int,
"address1": "String",
"address2": "String",
"category": "String"
}	status:200
	챌린지 참여	post	/challenges/{challenge_id}		status:200
	챌린지 인증	post	/challenges/{challenge_id}/record	{
"photos":["Sting",...],
"title": "String",
"cotent": "String"
}	status:200
	챌린지 댓글 기능	post	/challenges/records/{record_id}	{
”content”:”String”
}	status:200
	챌린지 댓글 조회	get	/challenges/records/{record_id}		
	챌린지 랭킹조회	get	/challenge/rank/{challenge_id}?duratio=week		{
    "rank_list":[
        {
            "nick_name":"String",
            "record_number":int
        }
        ...
    ]
}