# API 설계

***
대분류,기능,method,url,req,res,참고 사항
회원관리,회원가입,post,/users,"{
""name"": ""String"",
""nickname"": ""String"",
""password"": ""String"",
""email"": ""String"",
""address1"": ""String"",
""address2"": ""String""
}","{
""result"": ""joi(유효성검사)에 맞는 error값"",
""result"": ""success""
}",
,회원 닉네임 중복체크,get,/users/dupulicate-check/{nickname},/users/dupulicate-check/{nickname},status: 200,
,회원 아이디 찾기,post,/users/find-nick,"{
""email"": ""String"",
""password"": ""String""
}","{
""nickname"": ""String""
}",
,회원 password 임시 발급,post,/users/temp-password,"{
    ""nickname"": ""String"",
    ""email"": ""String""
}",status:200,
,회원정보 수정,put,/users/{user_id},"{
""email"": ""String"",
""password"": ""String"",
""address1"": ""String"",
""address2"": ""String"",
""category"":[""category_id"",""category_id"",""category_id""]
}",status:200,
,회원 로그아웃,delete,/users/logout,status:200,jwt 삭제,
챌린지,챌린지 찾기,get,/challenge?type=category&category=category,,"{    ""team-list"":[        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        },        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        }....    ]}",
,,get,/challenge?type=address&address1=address1&address2=address2,,"{    ""team-list"":[        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        },        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        }....    ]}",
,,get,/challenge?type=keyword&keyword=keyword,,"{    ""team-list"":[        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        },        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        }....    ]}",
,내가 참여중인 챌린지 조회,get,/challenge?type=user_id&user_id={user_id},,"{    ""team-list"":[        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        },        {            ""team_name"": ""String"",            ""limit"": int,            ""address1"": ""String"",            ""addreess2"": ""String"",            ""created_at"": date        }....    ]}",
,챌린지 생성,"post ",/challenge,"{
”user_id”:int,
”is_owner”: “Y”,
""team_name"":""String"",
""limit"": int,
""address1"": ""String"",
""address2"": ""String"",
""category"": ""String""
}",status:200,
,챌린지 참여,get,/challenge/{team_id},/challenge/{team_id},status:200,
,챌린지 인증,post,/challenge/record,"{
""team_id"":int,
""photos"":[""Sting"",...],
""title"": ""String"",
""cotent"": ""String""
}",status:200,
,챌린지 댓글 기능,post,/challenge/record/{record_id},"{
”content”:”String”
}",status:200,
,챌린지 랭킹조회,get,/challenge/rank/{team_id},"{
”duration”:”week/month/all”
}","{
    ""rank_list"":[
        {
            ""nick_name"":""String"",
            ""record_number"":int
        }
        ...
    ]
}",
,챌린지 쪽지 기능-쓰기,post,/challenge/letter/{sender_id},"{
”receiver”:receiver_id,
”content”:”String”
}","status:200
",
,챌린지 쪽지 기능-조회,get,/challenge/letter/{sender_id},,"{
    ""letters"":[
        {
            ""sender"": ""nick_name"",
            ""reciver"": ""nick_name""
            ""content"": ""String""
        }
        ...
    ]
}",