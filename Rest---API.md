**Создание группы:**     
Создается группа и аккаунт создателя для нее   
Запрос:
POST _/api/groups/create_   
    
    {
        GroupName: "Моя группа",
        CreatorDisplayableName: "Главный",
        CreatorPassword: "123aZ!",
    } 
Ответ содержит автосгенерированный username, отображаемое имя пользователя и группы.   
 
    {
        "userName": "aNmTegMRFY",
        "displayableName": "Главный",
        "group": "Моя группа",
        "role": "CreatorRole"
    }

**Приглашение управляющего(только для создателя):**    
Создается приглашение в группу для управляюшего.
Запрос:    
GET _/api/groups/invite_manager_     
В ответе будет код приглашения, роль, группа(для которой код предназначен) и дата, до которой действителен код
    
    {
        "invitationCode": "2aP5mbW6x2",
        "role": "ManagerrRole",
        "expirationDate": "2017-09-27T12:20:37.3727177Z",
        "groupName": "Моя группа"
    }


**Приглашение Исполнителя(только для создателя и управляющего):**    
Создается приглашение в группу для исполнителя.
Запрос:    
GET _/api/groups/invite_performer_   
В ответе будет код приглашения, роль, группа(для которой код предназначен) и дата, до которой действителен код

    {
        "invitationCode": "2aP5mbW6x2",
        "role": "PerformerRole",
        "expirationDate": "2017-09-27T12:20:37.3727177Z",
        "groupName": "Моя группа"
    }


**Принять приглашение**    
Принять приглашение в группу, указав отображаемое имя и пароль для входа.    
POST _/api/groups/accept_invitation_    

    {
        InvitationCode: "ugHtN2raUR",
        DisplayableName: "Иван Петрович",
        Password: "!Petrovich1"
    }

В ответе будет логин, имя пользователя, его роль, группа 
    
    {
        "userName": "aNmTegMRFY",
        "displayableName": "Главный",
        "group": "Моя группа",
        "role": "PerformerRole"
    }


**Выписать себе токен:**    
Выписать токен для совершения действий, требующих авторизации.
POST _/api/session/login_     

    {
        Username: "aNmTegMRFY",
        Password: "123aZ!",
        Role: "CreatorRole",
    }

В ответе будет:

    {
         "displayableName": "Главный",
         "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9uYW1lIjoiYU5tVGVnTVJGWSIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3MvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvcm9sZSI6IkNyZWF0b3JSb2xlIiwibmJmIjoxNTA2MjY2MDc4LCJleHAiOjE1MDYyNjYxMzgsImlzcyI6IkRlbGl2ZXJ5VHJhY2tlciIsImF1ZCI6Imh0dHA6Ly9sb2NhbGhvc3Q6NTAwMC8ifQ.1OkqJgSsZ6-uwrq0RmH99dP5L_h6z97PkNj29TkqmrQ",
         "role": "CreatorRole"
    }

**Получить информацию о текущей сессии:**    
Получить информацию о пользователе, предоставив токен.    
GET _/api/session/check_    
В ответе будет:

    {
         "displayableName": "SomeName"
         "group": "group",
         "role": "role"
         "userName" :"username",
         "position": {
              "latitude": 1,
              "longitude": 2,
         }
    }
