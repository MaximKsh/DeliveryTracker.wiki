**Создание группы:**     
Создается группа и аккаунт создателя для нее   
Запрос:
POST _/api/group/create_   
    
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

Возможные ошибки:    
400:

    {
        "errors": [
            {
                "code": "InvalidQueryParameter",
                "message": "GroupNameIsRequired",
                "info": null
            }
        ]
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

Возможные ошибки:
400
404 - текущий пользователь не найден в системе.


**Приглашение Исполнителя(только для создателя и управляющего):**    
Создается приглашение в группу для исполнителя.
Запрос:    
GET _/api/group/invite_performer_   
В ответе будет код приглашения, роль, группа(для которой код предназначен) и дата, до которой действителен код

    {
        "invitationCode": "2aP5mbW6x2",
        "role": "PerformerRole",
        "expirationDate": "2017-09-27T12:20:37.3727177Z",
        "groupName": "Моя группа"
    }

Возможные ошибки:
400
404 - текущий пользователь не найден в системе.

**Принять приглашение**    
Принять приглашение в группу, указав отображаемое имя и пароль для входа.    
POST _/api/group/accept_invitation_    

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
