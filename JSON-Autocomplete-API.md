
**Get suggestions for attendees**
----
  Returns json data about possible attendees related to the current user.

* **URL**

  /v1/autocompletion/attendee

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

   **Required:**
 
    * `search=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
```javascript
[
	{
		email : 'hey@jane.doe',
		name : 'Ms. JaneDoe'
	},
	{
		email : 'granny@jane.doe',
		name : 'Granny Jane Doe'
	}
]
```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1/autocompletion/attendee",
      dataType: "json",
      data: {
        search: 'Jane Doe'
      },
      type: "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```


**Get suggestions for locations**
----
  Returns json data about possible locations related to the current user.

* **URL**

  /v1/autocompletion/location

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

   **Required:**
 
    * `location=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**

```javascript
[
	{
		label : 'Am Kupfergraben 6',
		name : 'Ms. Jane Doe'
	},
	{
		label : '42 ABC Street',
		name : 'Granny Jane Doe'
	}
]
```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message: "Current user is not logged in" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1/autocompletion/location",
      dataType: "json",
      data: {
        location: 'Berlin'
      },
      type: "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
