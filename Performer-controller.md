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

**Завершить задание:**    

**Список нераспределённых заданий:**    

**Список заданий, выполняемых пользователем:**    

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