Данные методы API доступны только с токеном управляющего.    

**Выдать задание:**    
Выдать новое задания с указанными параметрами. Опционально можно указать дедлайн и конкретного исполнителя.        
POST _/api/manager/add_task_     
Запрос:        

    {
            Number:
            ShippingList:
            Details:
            Address: string
	    //Caption: "123",
	    //Content: "432",
            DateTimeRange: {
                 From:...
                 To:...
            }
	    // DeadlineDate: "6/19/2015 5:35:50",
	    Performer: "xaY8NAfXG2"
    }

Отправить всем уведомление о новом таске
Ответ(201):    

    {
        "id": "9cc59df9-2015-4812-9305-283f1595d139",
        "number": "123",
        "taskState": "TaskState_NewUndistributed"
    }

Возможные ошибки:    
400, 401, 403, 404

**Отменить выданное задание:**    
Выдать новое задания с указанными параметрами. Опционально можно указать дедлайн и конкретного исполнителя.        
POST _/api/manager/cancel_task_     
Запрос:

    {
	    Id: "9cc59df9-2015-4812-9305-283f1595d139"
    } 

Ответ:

    {
        "id": "9cc59df9-2015-4812-9305-283f1595d139",
        "caption": "123",
        "taskState": "TaskState_CancelledByManager"
    }

Возможные ошибки:    
400, 401, 403, 404

**Подробности о задании:**    
Получить информацию о задании.        
GET _/api/manager/task/{id}_     
Ответ:

    {
        "id": "9cc59df9-2015-4812-9305-283f1595d139",
        "taskState": "TaskState_CancelledByManager",
        "Number:
        ShippingList:
        Details:
        Address: string
        "authorUserName": "xaY8NAfXG2",
        "authorName": "Иван Петрович",
         authorSurname
        "performerUserName": null,
        "performerName": null,
         performerSurname
        "creationDate": "2017-10-13T13:23:23.99665",
        //"deadline": "2015-06-19T05:35:50",
        DateTimeRange: ... 
        "inWorkDate": null,
        "completionDate": "2017-10-13T13:31:47.030821"
    }

Возможные ошибки:    
400, 401, 403, 404

**Все выданные задания:**

**Выданные мной задания:**    
Получить список выданных заданий.    
GET _/api/manager/my_tasks_   
Ответ:

    [
        {
            "id": "9cc59df9-2015-4812-9305-283f1595d139",
            "taskState": "TaskState_CancelledByManager",
            "caption": "123",
            "contentPreview": "432",
            "senderUserName": "xaY8NAfXG2",
            "senderDisplayableName": "Иван Петрович",
            "performerUserName": null,
            "performerDisplayableName": null,
            "creationDate": "2017-10-13T13:23:23.99665",
            "deadline": "2015-06-19T05:35:50",
            "inWorkDate": null,
            "completionDate": "2017-10-13T13:31:47.030821"
        }
    ]  

Возможные ошибки:    
400, 401, 403, 404  

**Доступные исполнители:**    
Получить список доступных исполнителей.    
Показывать всех, в будущем можно по умному ранжировать       
GET _/api/manager/available_performers_    
Ответ:    

    [
        {
            "userName": "ygdPtea3Zn",
            surname:
            name
            phone
            //"instance":,
            //"role":,
            //"position": { // не нужно
                "longitude": 15,
                "latitude": 10
            }
        },
        {
            "userName": "stb8ex8EFW",
            "displayableName": "Иван Петрович",
            "group": null,
            "role": null,
            "position": {
                "longitude": 15,
                "latitude": 10
            }
        }
    ]


Возможные ошибки:    
400, 401, 403, 404  


// Добавить изменение исполнителя или сброс исполнителя для состояние новое (на потом)