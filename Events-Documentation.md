### Purpose

Provides functionality for Events

---

**GET /v1/events** <br />
Obtain current events.

Headers <br />
None

URL Parameters <br />
None

Response
```
{
	"meta": null,
	"data": {
		"id" : 1,
		"time": 1485488574,
		"last_updated": 1485488574,
		"location_id": 1,
		"location_name": 
		"longitude": 40.113926,
		"latitude": -88.224916,
		"name": "Breakfast",
		"qr_code": 1,
		"description": "Pancakes served for breakfast!"
	}
}
```

Some Notes on `location_id`:

| Value | Corresponding Location |
| ----- | ---------------------- |
| 1     | Thomas Siebel Center for Computer Science |
| 2     | Electrical and Computer Engineering Building |
| 3     | Illini Union            |
| 4     | Custom -- refer to longitude and latitude, and use the `location_name` parameter instead |

Non-zero `qr_code` determines whether if we need a QR code for the event or not

---

**POST /v1/events/update** <br />
Update an event. The event to be updated will be based off the id.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```
{
	"token": "0.imoolhq4hscn59kkq4cdq6srergcogb",
	"data": {
		"id" : 1,
		"time": 1485488574,
		"location_id": 2,
		"location_name": "This will not get displayed"
		"longitude": 40.113926,
		"latitude": -88.224916,
		"name": "Brunch",
		"qr_code": 1,
		"description": "Sorry our breakfast came late! We will now serve cereal and pancakes!"
	}
}
```

Some notes:

`last_updated` will be based off of the current server time.
All parameters are required in order to update the row. Or the server will throw an error.


Response
```
{
	"meta": null,
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was absent or invalid |
| InvalidParameterError | `Request Parameter(s)` | the request parameter did not contain all fields |

---
