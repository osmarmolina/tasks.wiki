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

    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js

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

    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js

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

    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js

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

    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js

    ```
