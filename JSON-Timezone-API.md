
**Get list of all available timezones**
----
  Returns json data about all available timezones.

* **URL**

  /v1/timezones/index.json

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  ```javascript
  ["AMERICA-NEW_YORK.ics", "EUROPE-BERLIN.ics", "EUROPE-LONDON.ics"]
  ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:**
  ```javascript
{ message: "Current user is not logged in" }
  ```

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1/timezones/index.json",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```


**Get definition for a timezone**
----
  Returns ics calendar formatted definition for a timezone.

* **URL**

  /v1/timezones/{Region}/{City}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    * `Region=[string]`
    * `City=[string]`

* **Data Params**

  None

* **Success Response:**

  ```ics
BEGIN:VTIMEZONE
TZID:Europe/Berlin
X-LIC-LOCATION:Europe/Berlin
BEGIN:DAYLIGHT
TZOFFSETFROM:+0100
TZOFFSETTO:+0200
TZNAME:CEST
DTSTART:19700329T020000
RRULE:FREQ=YEARLY;BYDAY=-1SU;BYMONTH=3
END:DAYLIGHT
BEGIN:STANDARD
TZOFFSETFROM:+0200
TZOFFSETTO:+0100
TZNAME:CET
DTSTART:19701025T030000
RRULE:FREQ=YEARLY;BYDAY=-1SU;BYMONTH=10
END:STANDARD
END:VTIMEZONE
  ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:**
  ```javascript
{ message: "Current user is not logged in" }
  ```

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v1/timezones/Europe/Berlin",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```