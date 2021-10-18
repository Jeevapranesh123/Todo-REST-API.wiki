### Signup API

#### Request

```
POST /auth/signup
```

#### Headers 
```
    Content-Type : application/json
```

#### PARAMS

#### Body raw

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
    "User": "name",
    "Email": "example@gmail.co"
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

### Login API

#### Request 

```
POST /auth/login
```

#### Headers 
```
    Content-Type : application/json
```

#### PARAMS

#### Body raw

```
{
    "email":"example@gmail.com",
    "password":"example"
}
```


#### Response
| Status Code | Description |
|-----------|-------------|
|200| Login Success |
|401| Password Mismatch or User Not Found |

#### Examples

200 OK

```
{
    "Message": "Login Success",
    "Data": {
        "Username": "example",
        "Email": "example@gmail.com",
        "Token": "<Authentication Token>"
    }
}
```

403 Forbidden

```
{
    "Error": "Password Mismatch"
}

{
    "Error": "User Not found"
}

```








