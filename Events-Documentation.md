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

---

**GET /v1/eventsapi/location** <br />
Returns all currently stored location objects.

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token from a ORGANIZER | Yes |

URL Parameter <br />
None

Response
```

```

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

Tag can either be `HACKATHON` or `SCHEDULE` for `ANNOUNCEMENT` view the `Announcement` documentation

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
| `Authorization` | a valid authentication token from an ORGANIZER| Yes |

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