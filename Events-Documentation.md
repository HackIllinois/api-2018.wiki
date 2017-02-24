### Purpose

Provides functionality for Events

---

**GET /v1/eventsapi** <br />
Obtain current events.

Headers <br />
None

URL Parameters <br />
None

Response
```

```

Small note about `tag`:
| Tag Name | About |
| -------- | ----- |
| SCHEDULE | Schedule related. Does not include hackathon starting, hacking starting, hacking ending, and hackathon ending. |
| HACKATHON | Hackathon related. Only includes hackathon starting, hacking starting, hacking ending, and hackathon ending, in no particular order. |

Non-zero `qr_code` determines whether if we need a QR code for the event or not

`last_updated` will be based off of the server time.

---

**GET /v1/eventsapi/location** <br />
Returns all currently stored location objects.

Headers <br />

None

URL Parameter <br />
None

Response
```

```

Some notes:

`last_updated` will be based off of the current server time.

---

**POST /v1/eventsapi/** <br />
Create an event. Locations must already exist

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a ORGANIZER | Yes |

Request
```

```

Response:
```

```

Some notes:

Small note about `tag`:

| Tag Name | About |
| -------- | ----- |
| SCHEDULE | Schedule related. Does not include hackathon starting, hacking starting, hacking ending, and hackathon ending. |
| HACKATHON | Hackathon related. Only includes hackathon starting, hacking starting, hacking ending, and hackathon ending, in no particular order. |

Non-zero `qr_code` determines whether if we need a QR code for the event or not

`last_updated` will be based off of the server time.

Errors: <br />

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `name` | an event with that name has already been created |

---

**POST /v1/eventsapi/location** <br />
Creates a location to use with the events

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a SUPERUSER | Yes |

Request
```

```

Response:
```

```

Errors: <br />

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `name` | a location with that name has already been created |

---