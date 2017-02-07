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
		"locations": [
			{
				"id": 1,
				"name": "Thomas Siebel Center for Computer Science",
				"longitude": 40.113926,
				"latitude": -88.224916
			},
			{
				"id": 2,
				"name": "Electrical and Computer Engineering Building",
				"longitude": 40.114828,
				"latitude": -88.228049
			}
		],
		"location_id": 1,
		"name": "Breakfast",
		"qr_code": 1,
		"description": "Pancakes served for breakfast!"
	}
}
```

Some Notes on `location_id`:
Location IDs 1, 2, 3 are reserved for the following(?):

| Value | Corresponding Location |
| ----- | ---------------------- |
| 1     | Thomas Siebel Center for Computer Science |
| 2     | Electrical and Computer Engineering Building |
| 3     | Illini Union            |

A Location ID 4 or above indicates that the location is new.

Non-zero `qr_code` determines whether if we need a QR code for the event or not

---

**POST /v1/events/update** <br />
Update an event. The event to be updated will be based off the id.
The location WILL NOT be updated with this endpoint.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```
{
	"data": {
		"id" : 1,
		"time": 1485488574,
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

Errors: <br />

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was absent or invalid |
| InvalidParameterError | `Request Parameter(s)` | the request parameter did not contain all fields |

---

**POST /v1/events/update/location** <br />
Update a event's location. The location to be updated will be based off the id.
The location WILL NOT be updated with this endpoint.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```
{
	"data": {
		[
			{
				"id": 1,
				"name": "Thomas Siebel Center for Computer Science",
				"longitude": 40.113926,
				"latitude": -88.224916
			},
			{
				"id": 2,
				"name": "Illini Union",
				"longitude": 40.113926,
				"latitude": -88.224916
			}
		]
	}
}
```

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
