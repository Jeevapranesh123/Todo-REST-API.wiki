### Signup API

#### Request

```
POST /auth/signup
```

#### Raw data - Type Json

| Attribute | Description |
|-----------|-------------|
| username | Any username that must be alphanumeric |
| email | Any Valid Email |
| password | Valid Password greater than 8 characters  |

#### Request Example

```
{
    "name":"name",
    "email":"example@gmail.com",
    "password":"example"
}
```

#### Response 
| Status Code | Description |
| ----------- | ----------- |
|  200  |Signup Success|
|  409  |Username or Email already Exists|

#### Examples

200 OK

```
{
    "Status": "Signup Success",
    "User": "Jeeva",
    "Email": "jpranesh14@gmail.co"
}
```

409 Conflict

```
{
    "status": "Signup Failed",
    "Message": "Email already exists"
}

{
    "status": "Signup Failed",
    "Message": "Username already exists"
}

```




