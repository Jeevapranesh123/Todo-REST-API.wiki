## Add Task

Add a New Task and Save it to Database

```
Note: Authorization Header needs to be sent in all the Subsequent Request which Perform CURD on Task
```

#### Request 
```
POST /todo/task/add
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```

#### PARAMS

#### BODY raw 

```
{
    "taskname":"1st Task",
    "due_date":12345
}
```

#### Response Examples

200 OK

```
{
    "Success": 1,
    "Message": "Task Added Succesfully",
    "data": {
        "Task_id": 1,
        "Task_Owner": "name",
        "Email": "example@gmail.com",
        "Task_Name": "1st task",
        "due_date": 12345,
        "completed": false
    }
}
```

401 Unauthorized

```
{
    "Error": "Unauthorized"
}

```

400 Bad Request 
```
{
    "Error": "Task Already Exist"
}
```

## Get Tasks

Gets all the Tasks associated with a User

#### Request 
```
POST /todo/tasks
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```

#### Response Examples

200 OK

```
{
    "Success": 1,
    "data": [
        {
            "_id": 1,
            "Task_Owner": "name",
            "Email": "example@gmail.com",
            "Task_Name": "1st task",
            "due_date": 12345,
            "completed": false,
            "archived": false
        }
    ]
}
```

401 Unauthorized
```
{
    "Error": "Unauthorized"
}
```

## Get Task by id

Get a Single task with Task id

#### Request 
```
POST /todo/task/{task_id}
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```
#### Response Examples

200 OK

```
{
    "Success": 1,
    "data": [
        {
            "_id": 1,
            "Task_Owner": "name",
            "Email": "example@gmail.com",
            "Task_Name": "1st task",
            "due_date": 12345,
            "completed": false,
            "archived": false
        }
    ]
}
```

401 Unauthorized
```
{
    "Error": "Unauthorized"
}
```
## Get Completed Tasks
Get the all the Completed Tasks Associated with a User

#### Request 
```
POST /todo/tasks/completed
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```
#### Response Examples

200 Ok
```
{
    "Success": 1,
    "data": [
        {
            "_id": 1,
            "Task_Owner": "name",
            "Email": "example@gmail.com",
            "Task_Name": "1st task",
            "due_date": 12345,
            "completed": true,
            "archived": false
        },
        {
            "_id": 2,
            "Task_Owner": "name",
            "Email": "example@gmail.com",
            "Task_Name": "2nd task",
            "due_date": 12345,
            "completed": true,
            "archived": false
        },]
}
```

401 Unauthorized
```
{
    "Error": "Unauthorized"
}
```

## Update Task by id
Complete a Task with Task id

#### Request 
```
POST /todo/task/complete/{task_id}
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```
#### Response Examples

200 Ok
```
{
    "Success": 1,
    "Message": "Task Completed",
    "Task_id": 4
}
```

400 Bad Request 
```
{
    "Error": "Task Already Completed"
}

{
    "Error": "Task Not Found"
}

```

401 Unauthorized

```
{
    "Error": "Unauthorized"
}
```

## Update Task by Name
Complete a Task with Taskname

#### Request 
```
POST /todo/task/complete/{task_id}
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```

#### PARAMS

#### BODY raw
```
{
    "taskname":"1st Task"
}
```

#### Response Examples

200 Ok
```
{
    "Success": 1,
    "Message": "Task Completed",
    "Task_id": 4
}
```

400 Bad Request 
```
{
    "Error": "Task Already Completed"
}

{
    "Error": "Task Not Found"
}

```

401 Unauthorized

```
{
    "Error": "Unauthorized"
}
```

## Update Due Date by Task id
Update the due date for a task with task id

#### Request 
```
POST /todo/task/update/duedate/{task_id}
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```
#### PARAMS

#### BODY raw 
```
{
    "duedate":5555555559999
}
```

#### Response Examples

200 Ok
```
{
    "Success": 1,
    "Message": "Due Date Updated",
    "Task_id": 1
}
```

400 Bad Request 
```
If Due date is lower than the current time
{
    "Error": "Due Date Invalid"
}

{
    "Error": "Task Not Found"
}

```

401 Unauthorized

```
{
    "Error": "Unauthorized"
}
```
## Update Due Date by Task Name
Update the due date for a task with task id

#### Request 
```
POST /todo/task/update/duedate
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```

#### PARAMS

#### BODY raw
```
{
    "taskname":"1st Task",
    "duedate":5555555559999
}
```

#### Response Examples

200 Ok
```
{
    "Success": 1,
    "Message": "Due Date Updated",
    "Task_id": 1
}
```

400 Bad Request 
```
If Due date is lower than the current time
{
    "Error": "Due Date Invalid"
}

{
    "Error": "Task Not Found"
}

```

401 Unauthorized

```
{
    "Error": "Unauthorized"
}
```

## Delete Task by id
Delete a Task with Task id

#### Request 
```
POST /todo/task/delete/{task_id}
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```

#### Response Examples

200 Ok

```
{
    "Success": 1,
    "Message": "Task deleted successfully",
    "Task_id": 1
}
```

400 Bad Request
```
{
    "Error": "Task Already Archived"
}
{
    "Error": "Task Not Found"
}
```

401 Unauthorized
```
{
    "Error": "Unauthorized"
}
```

## Delete Task by Task Name
Delete a Task with Task Name

#### Request 
```
POST /todo/task/delete
```

#### HEADERS

```
Authorization      :       Bearer <Auth Token>
Content-Type       :       application/json
```

#### PARAMS

#### BODY raw
```
{
    "taskname":"1st Task"
}
```

#### Response Examples

200 Ok

```
{
    "Success": 1,
    "Message": "Task deleted successfully",
    "Task_id": 1
}
```

400 Bad Request
```
{
    "Error": "Task Already Archived"
}
{
    "Error": "Task Not Found"
}
```

401 Unauthorized
```
{
    "Error": "Unauthorized"
}
```





