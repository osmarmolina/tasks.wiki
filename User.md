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

    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js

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

    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js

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

    ```
* **Error Response**

  * **StatusCode:** 404 <br />
  * **Content:** 
    ```js

    ```
