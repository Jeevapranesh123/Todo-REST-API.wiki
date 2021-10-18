### Signup API

#### Request

```
POST /auth/signup
```

#### Raw data - Type Json

| Key| Value |
|-----------|-------------|
| name | Any username that must be alphanumeric |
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

### Login API

#### Request 

```
POST /auth/login
```

#### Request Example

```
{
    "email":"jpranesh14@gmail.com",
    "password":"abc123"
}
```

#### Raw data - Type Json
| Key| Value|
|-----------|-------------|
| email | Email provided during Signup|
| password | Password Provided during Signup|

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
        "Username": "Jeeva14",
        "Email": "jpranesh14@gmail.com",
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








