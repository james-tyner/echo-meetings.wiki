## API Spec
### JSON Objects returned by API
#### User
```json
{
  "user": {
    "id": "",
    "name": "Tommy Trojan",
    "token": "",
    "username": "trojan.echo",
    "email": "trojan@usc.edu",
    "image": null
  }
}
```

#### Team
```json
[
  "team": {
    "id": "",
    "name": "Team Echo",
    "description": "",
    "color": "green",
    "members": [{
      "name": "Tommy Trojan",
      "username": "trojan.echo",
      "email": "trojan@usc.edu",
      "image": null
    }, {
      "name": "Mars Tan",
      "username": "mars.tanjx",
      "email": "jianxuat@usc.edu",
      "image": null
    }]
  }
]
```

#### Meeting
```json
{
  "meeting": {
    "id": "",
    "title": "",
    "time": "1553479225106",
    "location": "TTH 110",
    "invitees": [{
      "name": "Tommy Trojan",
      "username": "trojan.echo",
      "email": "trojan@usc.edu",
      "image": null
    }, {
      "name": "Mars Tan",
      "username": "mars.tanjx",
      "email": "jianxuat@usc.edu",
      "image": null
    }],
    "agendas": [],
    "team": {
      "id": "",
      "name": "Team Echo",
      "color": "green",
      "description": "",
      "members": [{
        "name": "Tommy Trojan",
        "username": "trojan.echo",
        "email": "trojan@usc.edu",
        "image": null
      }, {
        "name": "Mars Tan",
        "username": "mars.tanjx",
        "email": "jianxuat@usc.edu",
        "image": null
      }]
    },
    "start": "1553479225106",
    "end": "1553480225106"
  }
}
```

#### Agenda (nested in meeting)
```json
{
  "agenda": {
    "id": "",
    "title": "",
    "description": "",
    "notes": "",
    "tasks": [{
      "id": "",
      "name": "",
      "description": "",
      "due": "1553479225106",
      "status": "1"
    }]
  }
}
```

#### Task
```json
[
  {
    "id": 1,
    "name": "",
    "description": "",
    "due": "1553479225106",
    "status": 1,
    "team": {
      "id": "",
      "name": "Team Echo",
      "color": "green",
      "description": "",
      "members": [{
        "name": "Tommy Trojan",
        "username": "trojan.echo",
        "email": "trojan@usc.edu",
        "image": null
      }, {
        "name": "Mars Tan",
        "username": "mars.tanjx",
        "email": "jianxuat@usc.edu",
        "image": null
      }]
    }
  },
  {
    "id": 2,
    "name": "",
    "description": "",
    "due": "1553479225106",
    "status": 2,
    "team": {
      "id": "",
      "name": "Team Echo",
      "color": "green",
      "description": "",
      "members": [{
        "name": "Tommy Trojan",
        "username": "trojan.echo",
        "email": "trojan@usc.edu",
        "image": null
      }, {
        "name": "Mars Tan",
        "username": "mars.tanjx",
        "email": "jianxuat@usc.edu",
        "image": null
      }]
    }
  }
]
// statuses: 1 = upcoming, 2 = in progress, 3 = complete
```

#### Errors and Status Codes
If a request fails any validations, expect a 422 and errors in the following format:

```json
{
  "errors":{
    "body": [
      "can't be empty"
    ]
  }
}
```

##### Other status codes
401 for Unauthorized requests, when a request requires authentication but it isn't provided

403 for Forbidden requests, when a request may be valid but the user doesn't have permissions to perform the action

404 for Not found requests, when a resource can't be found to fulfill the request