# Search User

* **Headers**
  - `Authorization: Bearer <token>`

* **URL**

  {{URLBase}}/user/

* **Method:**

  `POST`

* **Request Object**

```js
{
  "username": "",  // Must be a valid string
  "name": "",      // Must be a valid string
  "user_id":  ""   // Must be a valid user_id from an existing user
}
```

* **Success Response:**
  
  * **StatusCode:** 200 <br />
  * **Content:** 
```js
{
    "error": false,
    "results": [
        {
            "id": 6,
            "user_id": "usr_c-6c18be0deabe",
            "name": "osmar",
            "password": "$2b$10$mmpSJvkuYAsMHq1g3pbIwe9hquGvYEZ9UX0K7Vip2dyV2.phxqfnS",
            "lastname": "",
            "username": "osmar",
            "rol": "admin"
        },
        {
            "id": 7,
            "user_id": "usr_a-d0fdc98456fa",
            "name": "melissa",
            "password": "$2b$10$ahRq6HXFWggsBy2rEdC9bu3jEwJ0nzZ2d/O5cy7G35yR5z.s5w/fm",
            "lastname": "",
            "username": "melissa",
            "rol": "admin"
        },
        {
            "id": 8,
            "user_id": "usr_a-c47972c7600a",
            "name": "andres",
            "password": "$2b$10$8UedK7jCrwtyUXzYeVw1reIqX2g50rc2BRXdRSzTw0mmLN5K8KEkq",
            "lastname": "",
            "username": "andres",
            "rol": "user"
        },
        {
            "id": 9,
            "user_id": "usr_6-846f406ec8b9",
            "name": "montse",
            "password": "$2b$10$ZC5xdn8ena1uUjnip1m4eu.8UPcjY3mP5PYQdkjjhLY1n4azFat/W",
            "lastname": "",
            "username": "montse",
            "rol": "user"
        },
        {
            "id": 10,
            "user_id": "usr_a-27f23c47ac13",
            "name": "lalo",
            "password": "$2b$10$2tsOtfgMmZr7Kjk0i4QKwOwfVkuAkppJABrADvjAzwE5hS//3AERC",
            "lastname": "",
            "username": "lalo",
            "rol": "user"
        },
        {
            "id": 11,
            "user_id": "usr_f-30e1a16fe9a3",
            "name": "marlen",
            "password": "$2b$10$if11DIDdAXPIqipmEerQquUcQyNQBJahnGmYUXVbispE53KeNL/.C",
            "lastname": "",
            "username": "marlen",
            "rol": "user"
        }
    ]
}
```
* **Error Response**

  * **StatusCode:** 403 <br />
  * **Content:** 
```js
{
    "error": true,
    "message": "Invalid permissions"
}
```

# Sign In

* **URL**

  {{URLBase}}/user/sign-in

* **Method:**

  `POST`

* **Request Object**

```js
{
  "username": "", // Must be a valid string. Must be required
  "password": "", // Must be a valid string. Must be required
  "lastname": "", // Must be a valid string. Must be required
  "name": "", // Must be a valid string. Must be required
  "rol":  "", // Must be a valid string.Valid values: "user" or "admin". Must be required
}
```

* **Success Response:**
  
  * **StatusCode:** 200 <br />
  * **Content:** 
```js
{
    "error": false,
    "results": [
        {
            "username": "tester",
            "name": "Tester"
        }
    ]
}
```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
```js
{
    "name": "Tester",
    "password": "309136",
    "username": "tester",
    "rol": "admin"
}
```

# Log In

* **URL**

  {{URLBase}}/user/log-in

* **Method:**

  `POST`

* **Request Object**

```js
{
  "username": "", // Must be a valid string. Must be required
  "password": "", // Must be a valid string. Must be required
}
```

* **Success Response:**
  
  * **StatusCode:** 200 <br />
  * **Content:** 
```js
{
    "error": false,
    "results": [
        {
            "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoiVGVzdGVyIiwidXNlcm5hbWUiOiJ0ZXN0ZXIiLCJ1c2VyX2lkIjoidXNyX2QtNTU0ZWRjNWMzNDNhIiwiaWF0IjoxNjg1NDc4MTY5LCJleHAiOjE2ODU1NjQ1Njl9.HAafhs9V4dbmDVlViReO9AQueyh5jqxy26sIC0RzduQ",
            "user_id": "usr_d-554edc5c343a",
            "name": "Tester",
            "username": "tester"
        }
    ]
}
```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
```js
{
    "error": true,
    "message": "wrong password or user"
}
```
