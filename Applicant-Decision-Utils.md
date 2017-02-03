### Purpose

Provides utilities for applicant decisions


**GET /v1/registration/attendee/all?category=x&ascending=x&page=x&count=x** <br />
Retrieve all attendees 

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token for ORGANIZER | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `page` | the page of the list of projects | No |
| `count` | the number of projects by page | No |
| `category` | the category to sort by | No |
| `ascending` | 0 or 1 depending on what order to sort by | No |


Response
```
{
  "meta": null,
  "data": {
    "attendees": [
      {
        "id": 3,
        "userId": 2,
        "firstName": "Aaron",
        "lastName": "Rodgers",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "UCB",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "INTERNSHIP",
        "github": "aaronRodgers",
        "linkedin": "aaronRodgers",
        "interests": "Deep Learning",
        "status": "ACCEPTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "Michael McCarthy",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      },
      {
        "id": 2,
        "userId": 1,
        "firstName": "Jay",
        "lastName": "Cutler",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "Vanderbilt",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "FULLTIME",
        "github": "jokeCutler",
        "linkedin": "jokeCutler",
        "interests": "Deep Learning",
        "status": "REJECTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "John Fox",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      }
    ]
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `page` | the value passed to `page` is not valid |
| InvalidParameterError | `count` | the value passed to `count` is not valid |
| InvalidParameterError | `category` | the value passed to `category` is not valid |
| InvalidParameterError | `ascending` | the value passed to `ascending` is not valid |

---

**GET /v1/registration/attendee/search?category=x&ascending=x&page=x&count=x&query=x** <br />
Retrieve all attendees 

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token for ORGANIZER | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `page` | the page of the list of projects | No |
| `count` | the number of projects by page | No |
| `category` | the category to sort by | No |
| `ascending` | 0 or 1 depending on what order to sort by | No |
| `query` | either the first or last name of the applicant | Yes |


Response
```
{
  "meta": null,
  "data": {
    "attendees": [
      {
        "id": 3,
        "userId": 2,
        "firstName": "Aaron",
        "lastName": "Rodgers",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "UCB",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "INTERNSHIP",
        "github": "aaronRodgers",
        "linkedin": "aaronRodgers",
        "interests": "Deep Learning",
        "status": "ACCEPTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "Michael McCarthy",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      },
      {
        "id": 2,
        "userId": 1,
        "firstName": "Jay",
        "lastName": "Cutler",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "Vanderbilt",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "FULLTIME",
        "github": "jokeCutler",
        "linkedin": "jokeCutler",
        "interests": "Deep Learning",
        "status": "REJECTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "John Fox",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      }
    ]
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `page` | the value passed to `page` is not valid |
| InvalidParameterError | `count` | the value passed to `count` is not valid |
| InvalidParameterError | `category` | the value passed to `category` is not valid |
| InvalidParameterError | `ascending` | the value passed to `ascending` is not valid |
| InvalidParameterError | `query` | the value passed to `query` is not valid |

---

**GET /v1/registration/attendee/filter?category=x&ascending=x&page=x&count=x&query=x** <br />
Filters out attendees

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token for ORGANIZER | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `page` | the page of the list of projects | No |
| `count` | the number of projects by page | No |
| `category` | the category to sort by | No |
| `ascending` | 0 or 1 depending on what order to sort by | No |
| `filterCategory` | attendee category to filter attendees by | Yes |
| `filterVal` | value to filter by | Yes |


Response
```
{
  "meta": null,
  "data": {
    "attendees": [
      {
        "id": 3,
        "userId": 2,
        "firstName": "Aaron",
        "lastName": "Rodgers",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "UCB",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "INTERNSHIP",
        "github": "aaronRodgers",
        "linkedin": "aaronRodgers",
        "interests": "Deep Learning",
        "status": "ACCEPTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "Michael McCarthy",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      },
      {
        "id": 2,
        "userId": 1,
        "firstName": "Jay",
        "lastName": "Cutler",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "Vanderbilt",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "FULLTIME",
        "github": "jokeCutler",
        "linkedin": "jokeCutler",
        "interests": "Deep Learning",
        "status": "REJECTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "John Fox",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      }
    ]
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `page` | the value passed to `page` is not valid |
| InvalidParameterError | `count` | the value passed to `count` is not valid |
| InvalidParameterError | `category` | the value passed to `category` is not valid |
| InvalidParameterError | `ascending` | the value passed to `ascending` is not valid |
| InvalidParameterError | `query` | the value passed to `query` is not valid |

---

**PUT /v1/registration/attendee/decision/:id <br />
Applies a decision to an attendess

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token for ORGANIZER | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `id` | the id of the attendee to apply a decision to | Yes |
| `priority` | the priority of the attendee | Yes |
| `wave` | the acceptance wave of the attendee | Yes |
| `status` | the status applied to the attendee | Yes |
| `acceptedEcosystemId` | the ecosystem the attendee is accepted in | No |
| `acceptanceType` | create or contribute based on their decision | No |


Response
```
{
  "meta": null,
  "data": {
    "attendees": [
      {
        "id": 3,
        "userId": 2,
        "firstName": "Aaron",
        "lastName": "Rodgers",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "UCB",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "INTERNSHIP",
        "github": "aaronRodgers",
        "linkedin": "aaronRodgers",
        "interests": "Deep Learning",
        "status": "ACCEPTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "Michael McCarthy",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      },
      {
        "id": 2,
        "userId": 1,
        "firstName": "Jay",
        "lastName": "Cutler",
        "shirtSize": "M",
        "diet": "NONE",
        "age": 33,
        "graduationYear": 2005,
        "transportation": "NOT_NEEDED",
        "school": "Vanderbilt",
        "major": "CS",
        "gender": "MALE",
        "professionalInterest": "FULLTIME",
        "github": "jokeCutler",
        "linkedin": "jokeCutler",
        "interests": "Deep Learning",
        "status": "REJECTED",
        "isNovice": 0,
        "isPrivate": 1,
        "hasLightningInterest": 0,
        "phoneNumber": null,
        "priority": 5,
        "wave": 4,
        "reviewer": "John Fox",
        "reviewTime": 1000,
        "acceptedEcosystemId": null,
        "acceptanceType": "create"
      }
    ]
  }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `page` | the value passed to `page` is not valid |
| InvalidParameterError | `count` | the value passed to `count` is not valid |
| InvalidParameterError | `category` | the value passed to `category` is not valid |
| InvalidParameterError | `ascending` | the value passed to `ascending` is not valid |
| InvalidParameterError | `query` | the value passed to `query` is not valid |

---