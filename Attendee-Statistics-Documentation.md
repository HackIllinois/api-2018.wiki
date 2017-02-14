### Purpose

Provides functionality for checking attendee application statistics. Stats are cached for 10 minutes before being requeried.

---

**GET /v1/stats** <br />
Fetch current attendee stats

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token | Yes |

URL Parameters <br />
None

Request Parameters <br />
None

Response
```
{
  "meta": null,
  "data": {
    "attendees": 100,
    "gender": {
      "MALE": 45,
      "FEMALE": 45,
      "NON_BINARY": 5,
      "OTHER": 5
    },
    "graduationYear": {
      "2017": 30,
      "2018": 25,
      "2019": 28,
      "2020": 17
    },
    "ecosystems": {
      "javascript": 32,
      "ios": 21,
      "android": 28,
      "ruby": 18,
      "python": 43,
      "embedded": 23,
      "linux": 22
    },
    "school": {
      "University of Illinois at Urbana-Champaign": 100
    },
    "transportation": {
      "NOT_NEEDED": 90,
      "BUS_REQUESTED": 5,
      "IN_STATE": 4,
      "OUT_OF_STATE": 1
    },
    "isNovice": {
      "0": 72,
      "1": 28
    },
    "diet": {
      "NONE": 80,
      "VEGETARIAN": 14,
      "VEGAN": 2,
      "GLUTEN_FREE": 4
    },
    "shirtSize": {
      "S": 30,
      "M": 40,
      "L": 18,
      "XL": 12
    },
    "major": {
      "Computer Science": 67,
      "Computer Engineering": 23,
      "Electrical Engineering": 10
    },
    "trackedEvents": {
      "First Snack": 80
    }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidHeaderError | `Authorization` | the authentication token was invalid or absent |