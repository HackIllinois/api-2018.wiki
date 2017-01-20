**POST /v1/rsvp/** <br />
Creates a new rsvp.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `isAttending` | boolean | Yes |
| `type` | type of their attendance: ['CREATE', 'CONTRIBUTE']| If isAttending is true |

Request
```
{
  "isAttending": "YES",
  "type": "CREATE"
}
```

Response
```
{
  "meta": null,
  "data": {
    "id": 1,
    "attendeeId": 1, 
    "isAttending": "YES",
    "type": "CREATE"
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `Attendee` | an RSVP for the requested attendee already exists |
| InvalidHeaderError | `Authorization` | the authentication token was invalid or absent |
---

**GET /v1/rsvp/** <br />
Allows requester to retrieve their rsvp. Requires requester to have already rsvp'ed.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token | Yes |

URL Parameters <br />
None

Response
```
{
  "meta": null,
  "data": {
    "id": 1,
    "attendeeId": 1, 
    "isAttending": "YES",
    "type": "CREATE"
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was invalid or absent |
| NotFoundError | N/A | a rsvp doesn't exist for the attendee|

---

**GET /v1/rsvp/{:id}** <br />
Retrieves information about a rsvp. Requires requester to have either the `ADMIN`
or `STAFF` permission. Identical to `GET /v1/rsvp/`.

---

**PUT /v1/rsvp/** <br />
Updates an attendee rsvp.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `isAttending` | boolean | Yes |
| `type` | type of their attendance: ['CREATE', 'CONTRIBUTE']| If isAttending is true |

Request
```
{
  "attendeeAttendance": "NO"
}
```

Response
```
{
  "meta": null,
  "data": {
    "id": 1,
    "attendeeId": 1, 
    "isAttending": "YES"
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| NotFoundError | `attendeeId` | a rsvp was not found for the attendee |
| InvalidHeaderError | `Authorization` | the authentication token was invalid or absent |

---

**PUT /v1/rsvp/{:id}** <br />
Updates an attendee rsvp. Requires requester to have either the ADMIN or STAFF permission. Identical to `PUT /v1/rsvp/`.