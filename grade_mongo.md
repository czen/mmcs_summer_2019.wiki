Конкретная задача:

Имеются данные в коллекциях teachers, disciplines, students базы данных grade-sync в mongodb: 
[дамп, полученный mongodump](/uploads/33d0471f87844d9975e28dbaa7733fd0/data.7z)

восстановить данные можно с помощью mongorestore

примеры записей:

teachers
``` json
{
    _id:"5cff97f86534be63c7bbe2fc",
    facultyId:"5cf7d0b6981dd867a621dad5",
    externalID:"000080969",
    inila:"A1733AF3899FADCB9B2D99C3A230829D557151FE",
    firstName:"Иван",
    secondName:"Иванович",
    lastName:"Иванов",
    jobPositionName:"Специалист по УМР",
    status:"Работает",
    departmentExternalID:"000000089",
    __v:0
}
```

disciplines
``` json
{
    _id:"5cff99f06534be63c7bbfcdd",
    facultyId:"5cf7d0b6981dd867a621dad5",
    planExternalID:"000131330",
    name:"Начертательная геометрия",
    externalID:"000000917",
    type:"РГР",
    teachers:[
        {
            hashSnils:"F39C0E8AF88B57EF1AE571C3DBE41AC1C6175330"
        },
        {
            hashSnils:"16269933963E08F7997D101C4E42BC8B59167455"
        },
        {
            hashSnils:""
        }
    ],
    __v:0
}
```

students
``` json
{
    _id:"5cff9bd26534be63c7bc3592",
    recordBooks:[
        {
            externalID:"ПП-18-0790",
            planExternalID:"000130790",
            facultyExternalID:"000001389",
            status:"Учится",
            degree:"Академический бакалавр",
            form:"Очная",
            speciality:"37.03.01 - Психология",
            grade:"1",
            group:"8"
        }
    ],
    facultyId:"5cf7d0b6981dd867a621dad7",
    externalID:"000219879",
    firstName:"Олег",
    secondName:"Олегович",
    lastName:"Олегов",
    __v:0
}

```

затем эти же, но немного модифицированные данные добавляются заново (в те же самые коллекции или в новые).

Например, по предыдущим примерам:

teachers
``` json
{
    _id:"5cff97f86534be63c7bbe2fc",
    facultyId:"5cf7d0b6981dd867a621dad5",
    externalID:"000080969",
    inila:"A1733AF3899FADCB9B2D99C3A230829D557151FE",
    firstName:"Иван",
    secondName:"Иванович",
    lastName:"Кофанофф",
    jobPositionName:"Зам. заместителя по проблемам замещения",
    status:"Работает",
    departmentExternalID:"000000099",
    __v:0
}
```

disciplines
``` json
{
    _id:"5cff99f06534be63c7bbfcdd",
    facultyId:"5cf7d0b6981dd867a621dad5",
    planExternalID:"000131330",
    name:"Начертательная геометрия",
    externalID:"000000917",
    type:"РГР",
    teachers:[
        {
            hashSnils:"F39C0E8AF88B57EF1AE571C3DBE41AC1C6175330"
        },
        {
            hashSnils:"16269933963E08F7997D101C4A42BC8B59167455"
        }
    ],
    __v:0
}
```

students
``` json
{
    _id:"5cff9bd26534be63c7bc3592",
    recordBooks:[
        {
            externalID:"ПП-18-0790",
            planExternalID:"000130790",
            facultyExternalID:"000001389",
            status:"Учится",
            degree:"Академический бакалавр",
            form:"Очная",
            speciality:"37.03.01 - Психология",
            grade:"1",
            group:"9"
        }
    ],
    facultyId:"5cf7d0b6981dd867a621dad7",
    externalID:"000219876",
    firstName:"Олег",
    secondName:"Олегович",
    lastName:"Олегов",
    __v:0
}

```

требуется найти в каждой коллекции: 
1. множества модифицированных записей
1. множества удаленных записей
1. множества новых записей



Общая задача в контексте работы Сервиса БРС:

1. запомнить данные синхронизации за вчерашний день
1. загрузить из SOAP 1C все данные за семестр по планам, преподавателей и студентов за все время (с 2000 - 2015г.)    

    ``` javascript
    const teachersStartDate = '2000-06-30T20:00:00.000+0000';
    const plansStudentsStartDate = '2015-05-30T06:00:00.000+0000';
    ```
1. собрать данные о студентах, дисциплинах (планах) и преподавателях в отдельных коллекциях  в виде плоской структуры, как это делается для визуализации в Redash
 сравнить данные за текущий и вчерашний дни по дисциплинам, студентам и преподавателям.
т.е.: построить списки документов, которые были добавлены, удалены или модифицированы за прошедший день.
1. построить запросы для отправки только изменившихся данных в СБРС

http://gitlab.mmcs.sfedu.ru/it-lab/grade/issues/457