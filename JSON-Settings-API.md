
**Get current view**
----
  Returns json data about the view that was used most recently by current user.

* **URL**

  /v1/config

* **Method:**

  `GET`
  
*  **URL Params**

  `{ key : "view" }`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ view : "month" }`

  * **Possible values:**

    * **Day-view:** `{ view : "agendaDay" }`
    * **Week-view:** `{ view : "agendaWeek" }`
    * **Month-view:** `{ view : "month" }`

  * **Default value:**

    * `{ view : "month" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1/config",
      dataType: "json",
      type : "GET",
      data : { key: "view" }
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Set current view**
----
  Sets the view that was used most recently by the user

* **URL**

  /v1/config/

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**

    * `key='view'`
 
    * `value=[string]`

     * **Possible values:**
       * `agendaDay`
        * `agendaWeek`
        * `month`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ view : "month" }`

  * **Possible values:**

    * **Day-view:** `{ view : "agendaDay" }`
    * **Week-view:** `{ view : "agendaWeek" }`
    * **Month-view:** `{ view : "month" }`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

  * **Code:** 422 UNPROCESSABLE ENTITY <br />
    **Content:** `{ message: "view not supported" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1/config",
      dataType: "json",
      type : "POST",
      data : { key: 'view', value: myview }
      success : function(r) {
        console.log(r);
      }
    });
  ```