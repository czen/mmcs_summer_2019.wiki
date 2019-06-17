осторожно, здесь **мытье окон**

по адресу http://grade-dev.mmcs.sfedu.ru:5000 работает redash, состоящий из 3 docker контейнеров, которые создаются из docker-compose

![image](/uploads/72f90d4ed3056569705fe9c9f56fe990/image.png)

для доступа к нескольким локально доступным экземплярам mongodb в redash-server и redash-worker запускаются ssh-туннели `ssh -4 -L 27010:localhost:27017 user@mongo.mmcs.sfedu.ru`

1. нужно настроить систему таким образом, чтобы туннели создавались автоматически при запуске контейнеров, доступ шел по ssh-ключу и при сбое подключения оно само восстанавливалось
2. можно добавить визуализацию данных об учебных планах и дисциплинах по факультетам
3. нужно добавить анализ данных о дисциплинах и студентах: по списку студентов определить, для какой формы обучения ведется дисциплина, сколько студентов на нее записаны, какого они курса, составить список номеров групп и т.п. Это можно делать запросами к mongodb на основе уже составленных запросов для http://grade-dev.mmcs.sfedu.ru:5000/dashboard/search

пример запроса для составления списка дисциплин:

``` json
{
    "collection": "synclogs",
    "aggregate": [{
        "$match": {
            "date":  {
                    "$gt": {
    			    	"$humanTime": "3 days ago"
    		        }
                },
            "type": "plans",
            "message": {
                "$in": ["grade response", "soap response"]
            } 
        }
    },  { 
        "$lookup": {
                    "from": "faculties",
                    "localField": "facultyId",
                    "foreignField": "_id",
                    "as": "facultyName"
                }
    }, {
         "$project":
           {
             "_id": 1,
             "date": 1,
             "type": 1,
             "gradeContent": {
                 "$cond": { "if": { "$eq": [ "$message", "grade response" ] }, "then": "$content.response", "else": "$null" }
               },
             "soapContent": {
                "$cond": { "if": { "$eq": [ "$message", "soap response" ] }, "then": "$content", "else": "$null" }
             },
             "facultyName": "$facultyName.name"
           }
    }, {
        "$group": {
            "_id": "$facultyId",
            "date": {"$first": "$date"},
            "facultyName": {"$first": "$facultyName"},
            "soapContent": { "$push": "$soapContent"},
            "gradeContent": { "$push": "$gradeContent"}
        }
    }, {
         "$project":
           {
             "_id": 1,
             "date": 1,
             "type": 1,
             "gradeContent": {
                 "$arrayElemAt": ["$gradeContent", 0]
             },
             "soapContent": {
                 "$arrayElemAt": ["$soapContent", 0]
             },
             "facultyName": 1
           }
    }, { "$project":  {
             "_id": 1,
             "date": 1,
             "content": {
                "$zip": {
                    "inputs": ["$gradeContent", "$soapContent"]
                }
             },
             "facultyName": 1
           }
    }, {
        "$unwind": "$content"
    }, { "$project":  {
             "_id": 1,
             "date": 1,
             "planIds": {
                "$arrayElemAt": ["$content", 0]
             },
             "planDatas": {
                "$arrayElemAt": ["$content", 1]
             },
            "planId": "$planDatas.planID",
             "facultyName": 1
           }
    },{ "$project":  {
             "_id": 1,
             "date": 1,
             "planIds": 1,
             "planDatas": 1,
             "planId": "$planDatas.externalID",
             "facultyName": 1
           }
    },{ "$project":  {
             "_id": 1,
             "date": 1,
             "content": {
                "$zip": {
                    "inputs": ["$planIds", "$planDatas.disciplines"],
                    "useLongestLength": true
                }
             },
             "facultyName": 1,
             "planId": 1
           }
    },{
        "$unwind": "$content"
    },{ "$project":  {
             "_id": 1,
             "date": 1,
             "disciplineId": {
                "$arrayElemAt": ["$content", 0]   
             },
             "discipline": {
                "$arrayElemAt": ["$content", 1]   
             },
             "facultyName": 1,
             "planId": 1
           }
    }]
}
```
