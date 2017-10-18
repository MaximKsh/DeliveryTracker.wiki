Данные методы API доступны только с токеном исполнителя.    

**Обновить местоположение:**    
POST _/api/performer/update_position_    
Запрос:     
   
    {
        Longitude: 15,
	Latitude: 10,
    }

Ответ:     
200 без содержания    
Возможные ошибки:    
400, 401, 404

**Перейти в нерабочее состояние:**    
POST _/api/performer/inactive_    
Ответ:    
200 без содержания    
Возможные ошибки:       
400, 401, 404    

**Взять задание в работу:**    
POST _/api/performer/take_task_to_work_     
Запрос:    

    {
        Id: "1f4c5b44-f65d-4866-9491-e86c176381df",
    }

Ответ:    

    {
        "id": "1f4c5b44-f65d-4866-9491-e86c176381df",
        "caption": "Task1",
        "taskState": "TaskState_InWork"
    }

Возможные ошибки:    
400, 401, 403, 404

**Завершить задание:**    
POST _/api/performer/complete_task_    
Запрос:     
   
    {
        Id: "97349457-dd90-4ff6-98ac-a9c71569dc23",
        TaskState: "TaskState_Performed"
    }

Ответ:

    {
        "id": "97349457-dd90-4ff6-98ac-a9c71569dc23",
        "caption": "Task2",
        "taskState": "TaskState_Performed"
    }

Возможные ошибки:    
400, 401, 403, 404

**Список нераспределённых заданий:**    
Получить список заданий в состоянии TaskState_NewUndistributed    
GET _/api/performer/undistributed_tasks/_     
Ответ:    

    [
        {
            "id": "1f4c5b44-f65d-4866-9491-e86c176381df",
            "taskState": "TaskState_NewUndistributed",
            "caption": "Task1",
            "contentPreview": "432",
            "senderUserName": "yYMfugE7rA",
            "senderDisplayableName": "Иван Петрович",
            "performerUserName": null,
            "performerDisplayableName": null,
            "creationDate": "2017-10-13T22:53:09.530908",
            "deadline": "2015-06-19T05:35:50",
            "inWorkDate": null,
            "completionDate": null
        },
        {
            "id": "97349457-dd90-4ff6-98ac-a9c71569dc23",
            "taskState": "TaskState_NewUndistributed",
            "caption": "Task2",
            "contentPreview": "432",
            "senderUserName": "yYMfugE7rA",
            "senderDisplayableName": "Иван Петрович",
            "performerUserName": null,
            "performerDisplayableName": null,
            "creationDate": "2017-10-13T22:53:20.382622",
            "deadline": "2015-06-19T05:35:50",
            "inWorkDate": null,
            "completionDate": null
        },
    ]   

Возможные ошибки:    
400, 401, 403, 404

**Список заданий, выполняемых пользователем:**    
GET _/api/performer/my_tasks/_     
Ответ:

    [
        {
            "id": "1f4c5b44-f65d-4866-9491-e86c176381df",
            "taskState": "TaskState_InWork",
            "caption": "Task1",
            "contentPreview": "432",
            "senderUserName": "yYMfugE7rA",
            "senderDisplayableName": "Иван Петрович",
            "performerUserName": "gm3rr3BT3E",
            "performerDisplayableName": "Иван Петрович",
            "creationDate": "2017-10-13T22:53:09.530908",
            "deadline": "2015-06-19T05:35:50",
            "inWorkDate": "2017-10-13T23:06:44.397976",
            "completionDate": null
        },
        {
            "id": "97349457-dd90-4ff6-98ac-a9c71569dc23",
            "taskState": "TaskState_Performed",
            "caption": "Task2",
            "contentPreview": "432",
            "senderUserName": "yYMfugE7rA",
            "senderDisplayableName": "Иван Петрович",
            "performerUserName": "gm3rr3BT3E",
            "performerDisplayableName": "Иван Петрович",
            "creationDate": "2017-10-13T22:53:20.382622",
            "deadline": "2015-06-19T05:35:50",
            "inWorkDate": "2017-10-13T23:08:48.745417",
            "completionDate": "2017-10-13T23:10:05.696594"
        }
    ]

Возможные ошибки:    
400, 401, 403, 404

**Подробности о задании:**    
Получить информацию о задании.        
GET _/api/performer/task/{id}_     
Ответ:

    {
        "id": "9cc59df9-2015-4812-9305-283f1595d139",
        "taskState": "TaskState_CancelledByManager",
        "caption": "123",
        "content": "432",
        "senderUserName": "xaY8NAfXG2",
        "senderDisplayableName": "Иван Петрович",
        "performerUserName": null,
        "performerDisplayableName": null,
        "creationDate": "2017-10-13T13:23:23.99665",
        "deadline": "2015-06-19T05:35:50",
        "inWorkDate": null,
        "completionDate": "2017-10-13T13:31:47.030821"
    }

Возможные ошибки:    
400, 401, 403, 404

// добавить резервирование из NewUndistributed в New