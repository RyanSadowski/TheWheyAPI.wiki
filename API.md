For any API routes besides Authenticating an account and Registering an account you will need a token. You can send your auth token in 3 different places. body.token OR query.token OR as a x-access-token header.

API accepts JSON or URL-Encoded

Send me an email at Sadowskiryan@gmail.com to get a postman collection.

# USER

***

## Register Account : POST /user/setup

### Example

{ "username":"CheryTr33Cutr", "password":"********", "firstName":"Abraham", "lastName":"Lincoln", "email":"CheryTr33Cutr@Wmail.net" }

### Returns

{ "success": true, "obj": { "__v": 0, "username": "CheryTr33Cutr", "password": "HASH", "firstName": "Abraham", "lastName": "Lincoln", "email": "CheryTr33Cutr@Wmail.net", "_id": "5940c48e799fd672fe0a7f6c", "xp": 0, "active": true, "updated_at": "2017-06-14T05:07:26.651Z" }, "body": "user registered" }

## Authenticate Account : POST /user/auth

### Example

{ "username":"CheryTr33Cutr", "password":"********" }

### Returns

{ "success": true, "token": "TOKEN", "username": "CheryTr33Cutr" }

***

All endpoints below this will need a token

***



## Get all Users : GET /user/all

### Example

HEADERS: x-access-token : "***token***"

### Returns

{
    "success": true,
    "message": "all users",
    "body": [
        {
            "id": 12,
            "username": "rip",
            "password": "$2a$10$Rjc5/0pM4Jl0FjbVhgFIpuJ2lvT7gAjClC3bj0TAsRGj3YkFAAGe6",
            "email": "test1@test.net",
            "first": "Ryan",
            "last": "Sadowski",
            "created": "2017-06-23T18:20:01.361Z",
            "lastlogin": "2017-06-23T18:20:01.361Z",
            "active": true,
            "strength": 0,
            "agility": 0,
            "stamina": 0,
            "endurance": 0,
            "exp": 0
        },
        {
            "id": 7,
            "username": "swiftmas",
            "password": "$2a$10$LJfM7jSWhhZ6Q6N9c1ZlI.Gkm3iP8u68smrX9gNp7xK8AlkZzl.2W",
            "email": "llinhamel@gmail.com",
            "first": "Collin",
            "last": "Hamel",
            "created": "2017-06-21T09:02:06.695Z",
            "lastlogin": "2017-06-21T09:02:06.695Z",
            "active": true,
            "strength": 0,
            "agility": 0,
            "stamina": 0,
            "endurance": 0,
            "exp": 9
        },
        {
            "id": 1,
            "username": "nemo",
            "password": "$2a$10$qZbM6JpBDx78OnTedNSNg.KZ.SUg9lSzyWJIPUYhM8zNE1bdJTDnG",
            "email": "nemo@nemo.nemo",
            "first": "nemo",
            "last": "nemo",
            "created": "2017-06-21T08:56:24.728Z",
            "lastlogin": "2017-06-21T08:56:24.728Z",
            "active": true,
            "strength": 0,
            "agility": 0,
            "stamina": 0,
            "endurance": 0,
            "exp": 7
        }
    ]
}



