# Create

* **Headers**
  - `Authorization: Bearer <token>`

* **URL**

  {{URLBase}}/tasks/new

* **Method:**

  `POST`

* **Request Object**

```js
{
  "title": "",           // Must be a valid string. Must be required 
  "description": "",     // Must be a valid string. Limit 255 characters. Must be required
  "is_public": false,       // Must be a valid boolean (true or false). Must be required
  "user_in_charge": "",  // Must be a valid user_id from an existing user. Must be required
  "tags": [],            // Must be a valid Array of strings. 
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
            "id": 19,
            "title": "Tarea de creacion de Api",
            "description": "Una api para administrar tareas y usuarios",
            "task_id": "tsk_6-661e32b549bf",
            "status": 0,
            "is_public": 1,
            "tags": [
                "nodejs",
                "MySql",
                "express"
            ],
            "created_user_id": "usr_c-6c18be0deabe",
            "created_by_name": "osmar",
            "id_user_in_charge": "usr_a-c47972c7600a",
            "name_user_in_charge": "andres"
        }
    ]
}
    ```
* **Error Response**

  * **StatusCode:** 400 <br />
  * **Content:** 
    ```js
{
    "error": true,
    "message": "The task is already in use"
}
    ```

# Search

* **Headers**
  - `Authorization: Bearer <token>`

* **URL**

  {{URLBase}}/tasks/

* **Method:**

  `POST`

* **Request Object**

```js
{
  "title": "",           // Must be a valid string,
  "user_in_charge": "",  // Must be a valid user_id from an existing user 
  "created_by": "",      // Must be a valid user_id from an existing user
  "tags": "",            // Must be a valid Array
  "num_reg": 10,         // Must be a valid number. Must be Required
  "page": 1              // Must be a valid number. Must be Required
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
            "title": "Segunda tarea",
            "description": "Api de creacion de tareas actualizada 2",
            "task_id": "tsk_8-fa0f25303c8a",
            "status": 1,
            "is_public": 0,
            "tags": [
                "nodejs",
                "MySql"
            ],
            "created_user_id": "usr_c-6c18be0deabe",
            "created_by_name": "osmar",
            "id_user_in_charge": "usr_a-c47972c7600a",
            "name_user_in_charge": "andres",
            "share_with_users": []
        },
        {
            "title": "Tarea de creacion de Api",
            "description": "Una api para administrar tareas y usuarios",
            "task_id": "tsk_6-661e32b549bf",
            "status": 0,
            "is_public": 1,
            "tags": [
                "nodejs",
                "MySql",
                "express"
            ],
            "created_user_id": "usr_c-6c18be0deabe",
            "created_by_name": "osmar",
            "id_user_in_charge": "usr_a-c47972c7600a",
            "name_user_in_charge": "andres",
            "share_with_users": []
        }
    ],
    "total_reg": 2,
    "num_reg": 100,
    "page": 1
}
    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js
{
    "error": true,
    "message": "\"task\" is not allowed"
}
    ```

# Update

* **Headers**
  - `Authorization: Bearer <token>`

* **URL**

  {{URLBase}}/tasks/

* **Method:**

  `PUT`

* **Request Object**

```js
{
  "task_id": "",         // Must be a valid task_id from an existing task. Must be required
  "title": "",           // Must be a valid string,
  "description": "",     // Must be a valid string. Limit 255 characters
  "is_public": false,    // Must be a valid boolean (true or false)
  "user_in_charge": "",  // Must be a valid user_id from an existing user
  "tags": "",            // Must be a valid Array
  "status": true         // Must be a valid boolean (true or false)
  "shared_by_users": []  // Must be a valid Array of valid user_id from an existing users
}
```

* **Success Response:**
  
  * **StatusCode:** 200 <br />
  * **Content:** 
    ```js
{
    "description": "Tarea de creacion de Api actualizada",
    "task_id": "tsk_6-661e32b549bf",
    "status": true,
    "shared_by_users": [
        "usr_a-d0fdc98456fa",
        "usr_a-c47972c7600a",
        "usr_6-846f406ec8b9"
    ],
    "tags": ["nodejs", "express", "javascript", "mysql"]
}
    ```
* **Error Response**

  * **StatusCode:** 400 <br />
  * **Content:** 
    ```js
{
    "error": false,
    "results": [
        {
            "description": "Tarea de creacion de Api actualizada",
            "task_id": "tsk_6-661e32b549bf",
            "status": true,
            "shared_by_users": [
                "usr_a-d0fdc98456fa",
                "usr_a-c47972c7600a",
                "usr_6-846f406ec8b9"
            ],
            "tags": [
                "nodejs",
                "express",
                "javascript",
                "mysql"
            ]
        }
    ]
}
    ```

# Delete

* **Headers**
  - `Authorization: Bearer <token>`

* **URL**
  
  {{URLBase}}/tasks/:id

* **Method:**

  `DELETE`

* **Data Params**

  "task_id": "",         // Must be a valid task_id from an existing task. Must be required

* **Success Response:**
  
  * **StatusCode:** 200 <br />
  * **Content:** 
    ```js
{
    "error": false,
    "results": [
        {
            "id": 19,
            "title": "Tarea de creacion de Api",
            "description": "Tarea de creacion de Api actualizada",
            "task_id": "tsk_6-661e32b549bf",
            "status": 1,
            "is_public": 1,
            "tags": [
                "nodejs",
                "MySql",
                "express"
            ],
            "created_user_id": "usr_c-6c18be0deabe",
            "created_by_name": "osmar",
            "id_user_in_charge": "usr_a-c47972c7600a",
            "name_user_in_charge": "andres"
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
    "message": "Task not found"
}
    ```
