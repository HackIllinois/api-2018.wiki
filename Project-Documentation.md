### Purpose

Provides functionality for creating, modifying, and accessing projects.

---

**POST /v1/project** <br />
Creates a new project

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token for ORGANIZERS | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `name` | a valid, unused name of length up to 100 characters | Yes |
| `description` | a string of length up to 255 characters | Yes |
| `repo` | a link to the project of length up to 255 characters | Yes |
| `isPublished` | boolean denoting the state of the project | No |

Request
```
{
	"name": "ReactJS",
	"description": "A declarative, efficient, and flexible JavaScript library for building user interfaces", 
    "repo": "https://github.com/facebook/react",
    "isPublished": true
}
```

Response
```
{
        "meta": null,
        "data": {
             "name": "ReactJS",
             "description": "A declarative, efficient, and flexible JavaScript library for building user interfaces",
             "repo": "https://github.com/facebook/react",
             "isPublished": true,
             "id": 1
        }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `name` | a project with the requested name already exists |
| UnauthorizedError | user | the requesting user is not an organizer |

---

**GET /v1/project/{:id}** <br />
Retrieve a project by ID

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token for ALL | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `id` | the id of the project to retrieve | Yes |


Response
```
{
        "meta": null,
        "data": {
             "id": 1,
             "name": "ReactJS",
             "description": "A declarative, efficient, and flexible JavaScript library for building user interfaces",
             "repo": "https://github.com/facebook/react",
             "isPublished": true
        }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| NotFoundError | `id` | a project with the requested id does not exist |
| UnauthorizedError | user | the requesting user is not an organizer |

---

**PUT /v1/project/{:id}** <br />
Updates an existing project with new attributes

Headers <br />

| Header        | Description           | Required  |
| ------------- | --------------------- | --------- |
| `Authorization` | a valid authentication token for ORGANIZERS | Yes |

URL Parameters <br />
None

Request Parameters <br />

| Parameter        | Description           | Required  |
| ---------------- | --------------------- | --------- |
| `id` | the id of the project to update | Yes |
| `name` | a valid, unused name of length up to 100 characters | Yes |
| `description` | a string of length up to 255 characters | Yes |
| `repo` | a link to the project of length up to 255 characters | Yes |
| `isPublished` | boolean denoting the state of the project | No |

Request
```
{
	"name": "React Native",
	"description": "A framework for building native apps with React", 
    "repo": "https://github.com/facebook/react-native",
    "isPublished": true
}
```

Response
```
{
        "meta": null,
        "data": {
             "name": "React Native",
             "description": "A framework for building native apps with React",
             "repo": "https://github.com/facebook/react-native",
             "isPublished": true,
             "id": 1
        }
}
```

Errors: <br>

| Error        | Source | Cause  |
| ------------ | ------ | ------ |
| InvalidParameterError | `name` | a project with the requested name already exists |
| UnauthorizedError | user | the requesting user is not an organizer |

