Every request is scoped and requires authentication except login

## Team
### Get all Teams
`GET /api/team`

Example response:

```json
{
  "teams": [{
    "id": "",
    "name": "Team Echo",
    "description": "",
    "color": "green",
    "members": [{
      "id": "",
      "name": "Mars Tan",
      "username": "mars.tanjx",
      "email": "jianxuat@usc.edu",
      "image": null
    }]
  }]
}
```

### Create a Team
`POST /api/team`

Example request body:

```json
{
  "team": {
    "name": "Team Echo",
    "description": "",
    "color": "green",
    "members": [{"id": ""}, {"id": ""}]
  }
}
```

Authentication required, will return a Team

Required fields: name, color

Optional fields: description, body, members as an array of Strings

### Update Team
`PUT /api/team/:team_id`

Optional fields: name, description, members

### Delete Team
`DELETE /api/team/:team_id`

## Meeting
### Get all Meetings
`GET /api/meeting`

Example response:

```json
{
  "meetings": [{
    "id": "",
    "title": "",
    "time": "1553479225106",
    "location": "TTH 110",
    "invitees": [{
      "name": "Tommy Trojan",
      "username": "trojan.echo",
      "email": "trojan@usc.edu",
      "image": null
    }],
    "agendas": [{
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
    }],
    "team": {
      "id": "",
      "name": "Team Echo",
      "description": "",
      "color": "green",
      "members": [{
        "name": "Mars Tan",
        "username": "mars.tanjx",
        "email": "jianxuat@usc.edu",
        "image": null
      }]
    },
    "start": "1553479225106",
    "end": "1553480225106"
  }]
}
```

### Create Meeting
`POST /api/meeting`

Example request body:

```json
{
  "meeting": {
    "title": "",
    "time": "1553479225106",
    "location": "TTH 110",
    "invitees": [{
      "name": "Tommy Trojan",
      "username": "trojan.echo",
      "email": "trojan@usc.edu",
      "image": null
    }],
    "team": {"id": ""}
  }
}
```

Authentication required, will return a Meeting

Required fields: title, time, team

Optional fields: location, invitees

### Update Meeting
`PUT /api/meeting/:meeting_id`

Optional fields: title, time, location, invitees

### Delete Meeting
`DELETE /api/meeting/:meeting_id`

## Agenda
### Get all Agendas
Use `GET /api/meeting`

### Create Agenda
`POST /api/meeting/:meeting_id/agenda`

Example request body:

```json
{
  "agenda": {
    "title": "",
    "description": "",
    "notes": "",
    "tasks": [{
      "name": "",
      "description": "",
      "due": "1553479225106",
      "status": "1"
    }]
  }
}
```

Authentication required, will return an Agenda

Required fields: title

Optional fields: description, notes, tasks

### Update Agenda
`PUT /api/meeting/:meeting_id/agenda/:agenda_id`

Authentication required, will return an Agenda

Optional fields: title, description, notes, tasks

### Delete Agenda
`DELETE /api/meeting/:meeting_id/agenda/:agenda_id`

Authentication required, will return an Agenda

## Task
### Get all Tasks
`GET /api/task​`

Example response:

```json
{
  "tasks": [{
    "id": "",
    "name": "",
    "description": "",
    "due": "1553479225106",
    "status": "1"
  }]
}
```

### Update Task
`PUT /api/task/:task_id​`

```json
{
  "task": {
    "name": "",
    "description": "",
    "due": "1553479225106",
    "status": "1"
  }
}
```

Optional fields: name, description, due, status
