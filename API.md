For any API routes besides Authenticating an account and Registering an account you will need a token. You can send your auth token in 3 different places. body.token OR query.token OR as a x-access-token header.

API accepts JSON or URL-Encoded

Send me an email at Sadowskiryan@gmail.com to get a postman collection.

# USER

***

## Register Account : POST /user/setup

### Example

{

  "username":"CheryTr33Cutr",

  "password":"********",

  "firstName":"Abraham",

  "lastName":"Lincoln",

  "email":"CheryTr33Cutr@Wmail.net"

}

### Returns

{

    "success": true,

    "id": 14,

    "body": "user registered"

}

## Authenticate Account / Get Token: POST /user/auth

### Example

{

  "username":"CheryTr33Cutr",

  "password":"********"

}

### Returns

{

    "success": true,

    "token": "THIS IS YOUR TOKEN STRING",

    "username": "CheryTr33Cutr"

}

***

All endpoints below this will need a token

***



## Get all Users : GET /user/all

HEADERS: x-access-token : "THIS IS YOUR TOKEN STRING"

### Returns

{

    "success": true,

    "message": "all users",

    "body": [

        {

            "id": 1,

            "username": "nemo",

            "first": "nemo",

            "last": "nemo",

            "created": "2017-06-21T08:56:24.728Z",

            "lastlogin": "2017-06-21T08:56:24.728Z",

            "active": true,

            "strength": 0,

            "agility": 0,

            "stamina": 0,

            "endurance": 0,

            "exp": 20

        },

         .......

        {

            "id": 15,

            "username": "CheryTr33Cutr",

            "first": "Abraham",

            "last": "Lincoln",

            "created": "2017-06-25T09:09:38.628Z",

            "lastlogin": "2017-06-25T09:09:38.628Z",

            "active": true,

            "strength": 0,

            "agility": 0,

            "stamina": 0,

            "endurance": 0,

            "exp": 0

        }

    ]

## Get a Single User's Data : GET /user/stats/:ID

HEADERS: x-access-token : "THIS IS YOUR TOKEN STRING"

### Returns

{

    "success": true,

    "message": "user stats",

    "body": [

        {

            "id": 15,

            "username": "CheryTr33Cutr",

            "email": "CheryTr33Cutr@Wmail.net",

            "first": "Abraham",

            "last": "Lincoln",

            "created": "2017-06-25T09:09:38.628Z",

            "lastlogin": "2017-06-25T09:09:38.628Z",

            "active": true,

            "strength": 0,

            "agility": 0,

            "stamina": 0,

            "endurance": 0,

            "exp": 0

        }

    ]

}

***

# Lifts & Workouts

***

## Get List of Lifts : GET /lifts/all

HEADERS: x-access-token : "THIS IS YOUR TOKEN STRING"

### Returns

{

    "success": true,

    "message": "all lifts",

    "body": [

        {

            "id": 1,

            "name": "Bench Press",

            "desc": "bench the bar dummie",

            "muscle_group": "flex with dem pecs",

            "pic": "( .)Y( .)"

        },

        {

            "id": 2,

            "name": "Back Squat",

            "desc": "They make you shorter but you regain your height when you finish the rep",

            "muscle_group": "Glootz",

            "pic": "JUICY"

        }

    ]

}

## Log A completed Workout : POST /lifts/workout

### Example

{

    "user_id":1,

    "type_id":5,

    "name":"test Workout",

    "description":"I did a workout today, PR squat of 1000#",

    "lifts":[

      {

        "lift_id":2,

        "sets":3,

        "reps":8,

        "weight":1000,

        "notes":"that was heavy"

    },

    {

        "lift_id":1,

        "sets":3,

        "reps":8,

        "weight":135,

        "notes":"bench"

    }

  ]

}

### Returns

{

    "success": true,

    "body": "workout registered"

}