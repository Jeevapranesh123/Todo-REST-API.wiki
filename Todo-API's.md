### Add Task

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





