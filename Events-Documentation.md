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
  "data": [
    {
      "id": 1,
      "name": "Breakfast-Lunch",
      "shortName": "Brunch",
      "qrCode": 1,
      "description": "Sorry our breakfast came late! We will now serve cereal and pancakes!",
      "updated": 1486697760,
      "startTime": 1485488574,
      "endTime": 1486614991,
      "tag": "SCHEDULE",
      "locations": []
    },
    {
      "id": 2,
      "name": "TestingStuff",
      "shortName": "Test",
      "qrCode": 1,
      "description": "Testing 123 849u129123ojiafer",
      "updated": 1486697767,
      "startTime": 1485488574,
      "endTime": 1486614991,
      "tag": "SCHEDULE",
      "locations": [
        {
          "id": 2,
          "name": "Electrical Computer Engineering Building",
          "shortName": "ECEB",
          "longitude": 40.114828,
          "latitude": -88.228049
        }
      ]
    },
    {
      "id": 3,
      "name": "Breakfast-Lunch",
      "shortName": "Brunch",
      "qrCode": 1,
      "description": "Sorry our breakfast came late! We will now serve cereal and pancakes!",
      "updated": 1486697840,
      "startTime": 1485488574,
      "endTime": 1486614991,
      "tag": "SCHEDULE",
      "locations": [
        {
          "id": 1,
          "name": "Thomas Siebel Center for Computer Science",
          "shortName": "Thomas Siebel Center",
          "longitude": 40.113926,
          "latitude": -88.224916
        },
        {
          "id": 2,
          "name": "Electrical Computer Engineering Building",
          "shortName": "ECEB",
          "longitude": 40.114828,
          "latitude": -88.228049
        }
      ]
    }
  ]
}
```

Small note about `tag`:
| Tag Name | About |
| -------- | ----- |
| SCHEDULE | Schedule related. Does not include hackathon starting, hacking starting, hacking ending, and hackathon ending. |
| HACKATHON | Hackathon related. Only includes hackathon starting, hacking starting, hacking ending, and hackathon ending, in no particular order. |

Non-zero `qr_code` determines whether if we need a QR code for the event or not

`last_updated` will be based off of the server time.

---

**GET /v1/events/locations** <br />
Returns all currently stored location objects.

Headers <br />

None

Request
None

Some notes:

`last_updated` will be based off of the current server time.
All parameters are required in order to update the row. Or the server will throw an error.


Response
```
{
  "meta": null,
  "data": [
    {
      "id": 1,
      "name": "Thomas Siebel Center for Computer Science",
      "shortName": "Thomas Siebel Center",
      "longitude": 40.113926,
      "latitude": -88.224916
    },
    {
      "id": 2,
      "name": "Electrical Computer Engineering Building",
      "shortName": "ECEB",
      "longitude": 40.114828,
      "latitude": -88.228049
    }
  ]
}
```

**POST /v1/events/create** <br />
Create an event. Locations can either be constructed, or reuse ones that already exist.
If an `id` is provided for a location, it will use that to query the database to see if that location exists.
When `id` is not provided for a location, it will create a new location.
Note that there is no sanity check for duplicate detection, so it is possible to create a duplicate.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a ORGANIZER | Yes |

Request
1. When you just want to create an event without locations
```
{
    "startTime": 1485488574,
    "endTime": 1486614991,
    "name": "TestingStuff",
    "qrCode": 1,
    "shortName": "Test",
    "description": "Testing 123 849u129123ojiafer"
}
```
2. When you want to create an event and add locations
```
{
    "startTime": 1485488574,
    "endTime": 1486614991,
    "name": "Breakfast-Lunch",
    "qrCode": 1,
    "shortName": "Brunch",
    "description": "Sorry our breakfast came late! We will now serve cereal and pancakes!",
    "locations": [
        {
            "name": "Thomas Siebel Center for Computer Science",
            "shortName": "Thomas Siebel Center",
            "longitude": 40.113926,
            "latitude": -88.224916
        },
        {
            "name": "Electrical Computer Engineering Building",
            "shortName": "ECEB",
            "longitude": 40.114828,
            "latitude": -88.228049
        }
    ]
}
```
3. When you want to create an event and use some existing locations
```
{
  "meta": null,
  "data": {
    "name": "Breakfast-Lunch",
    "shortName": "Brunch",
    "description": "Sorry our breakfast came late! We will now serve cereal and pancakes!",
    "qrCode": true,
    "startTime": 1485488574,
    "endTime": 1486614991,
    "tag": "SCHEDULE",
    "updated": 1486705296.508,
    "id": 4,
    "locations": [
      {
        "id": 1,
      },
      {
        "name": "Electrical Computer Engineering Building",
        "shortName": "ECEB",
        "latitude": -88.228049,
        "longitude": 40.114828,
      }
    ]
  }
}
```

Response:
```
{
  "meta": null,
  "data": {
    "name": "Breakfast-Lunch",
    "shortName": "Brunch",
    "description": "Sorry our breakfast came late! We will now serve cereal and pancakes!",
    "qrCode": true,
    "startTime": 1485488574,
    "endTime": 1486614991,
    "tag": "SCHEDULE",
    "updated": 1486705296.508,
    "id": 4,
    "locations": [
      {
        "id": 1,
        "name": "Thomas Siebel Center for Computer Science",
        "shortName": "Thomas Siebel Center",
        "longitude": 40.113926,
        "latitude": -88.224916
      },
      {
        "name": "Electrical Computer Engineering Building",
        "shortName": "ECEB",
        "latitude": -88.228049,
        "longitude": 40.114828,
        "id": 3
      }
    ]
  }
}
```

Some notes:

Small note about `tag`:
| Tag Name | About |
| -------- | ----- |
| SCHEDULE | Schedule related. Does not include hackathon starting, hacking starting, hacking ending, and hackathon ending. |
| HACKATHON | Hackathon related. Only includes hackathon starting, hacking starting, hacking ending, and hackathon ending, in no particular order. |

Non-zero `qr_code` determines whether if we need a QR code for the event or not

`last_updated` will be based off of the server time.

Almost all parameters are required in order to update the row, the only one explicity required is `locations`. Else, the server will throw an error.

Errors: <br />

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| SqlError | `Request Parameter(s)` | an invalid id was passed |

---

**POST /v1/events/delete** <br />
Delete an Event. This will only delete the event, and will not touch locations.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```
{
	"eventId": 4
}
```

Response:
```
{
  "meta": null,
  "data": {}
}
```

---

**POST /v1/events/deleteReference** <br />
Remove reference for all events with `eventIds` and `locationIds`. If `eventIds` is null, it removes all references in `locationIds`. If `locationIds` is null, it removes all event references with `eventIds`.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |


Request

There are some examples below:
1. Remove all events with `eventIds`, such that it also references `locationIds`
```
{
	"eventIds": [1,2],
	"locationIds": [1,2,3]
}
```
This will remove locations 1,2,3 from events 1,2.

2. Remove all locations from events with `eventIds`
```
{
	"eventIds": [1,2]
}
```
This will remove all locations from events 1 and 2.

3. Remove all events with location `locationIds`
```
{
	"locationIds": [1,2,3]
}
```
This will remove locations 1,2,3 from all events.



Response
```
{
	"meta": null,
	"data": {}
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was absent or invalid |

---
**POST /v1/events/locations** <br />
Create a location. There will not be any checking for duplicates.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```
{
	"name": "Thomas Siebel Center for Computer Science",
	"shortName": "Siebel",
	"longitude": 40.113926,
	"latitude": -88.224916
}
```

Response
```
{
  "meta": null,
  "data": {
    "name": "Thomas Siebel Center for Computer Science",
    "shortName": "Siebel",
    "latitude": -88.224916,
    "longitude": 40.113926,
    "id": 4
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was absent or invalid |

---

**POST /v1/events/addLocation** <br />
Add locations in `locationIds` to a single event with an id specified. Returns a JSON of a new event.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```
{
	"eventId": 1,
	"locationIds": [1,2,3]
}
```

Response
```
{
  "meta": null,
  "data": {
    "id": 1,
    "name": "Breakfast-Lunch",
    "shortName": "Brunch",
    "qrCode": 1,
    "description": "Sorry our breakfast came late! We will now serve cereal and pancakes!",
    "updated": 1486697760,
    "startTime": 1485488574,
    "endTime": 1486614991,
    "tag": "SCHEDULE",
    "locations": [
      {
        "id": 1,
        "name": "Thomas Siebel Center for Computer Science",
        "shortName": "Thomas Siebel Center",
        "longitude": 40.113926,
        "latitude": -88.224916
      },
      {
        "id": 2,
        "name": "Electrical Computer Engineering Building",
        "shortName": "ECEB",
        "longitude": 40.114828,
        "latitude": -88.228049
      },
      {
        "id": 3,
        "name": "Electrical Computer Engineering Building",
        "shortName": "ECEB",
        "longitude": 40.114828,
        "latitude": -88.228049
      }
    ]
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was absent or invalid |
| SqlError | `Request Parameter(s)` | an invalid id was passed |

---

**POST /v1/events/locations/addEvent** <br />
Add a single location in to the events specified in `eventIds`. Does not return a JSON of a new event.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```
{
	"eventIds": [1,2,3],
	"locationId": 2
}
```

Response
```
{
	"meta": null,
	"data": {}
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was absent or invalid |
| SqlError | `Request Parameter(s)` | an invalid id was passed |

---
