**Выписать себе токен:**    
Выписать токен для совершения действий, требующих авторизации.    
POST _/api/session/login_     

    {
        Username: "aNmTegMRFY",
        Password: "123aZ!",
        Role: "CreatorRole",
    }

В ответе будет:
200     

    {
        "user": {
            "userName": "PEhWkBnYWq",
            "displayableName": "123",
            "group": "123",
            "role": "CreatorRole",
            "position": null
        },
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9uYW1lIjoiUEVoV2tCbllXcSIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3MvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvcm9sZSI6IkNyZWF0b3JSb2xlIiwibmJmIjoxNTA3ODk5MDc4LCJleHAiOjE1MDc4OTkxMzgsImlzcyI6IkRlbGl2ZXJ5VHJhY2tlciIsImF1ZCI6Imh0dHA6Ly9sb2NhbGhvc3Q6NTAwMC8ifQ.BanIhJ4xqo6uMZbA7UgaTqFXQyUdIeierF0LBVx9SdQ"
    }

Возможные ошибки:    
400, 401

**Получить информацию о текущей сессии:**    
Получить информацию о пользователе, предоставив токен.    
GET _/api/session/check_    
В ответе будет:

    {
        "userName": "stb8ex8EFW",
        "displayableName": "Иван Петрович",
        "group": "123",
        "role": "PerformerRole",
        "position": {
            "longitude": 15,
            "latitude": 10
        }
    }

Возможные ошибки:
401