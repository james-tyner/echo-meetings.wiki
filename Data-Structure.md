## Database data structure
Mongodb

Everything has a unique ID and is assigned to it automatically.

### User
- name
- username
- password (encrypted)
- email

### Team
- name
- description
- color
- members: [user_id]

### Meeting
- title
- time: timestamp
- location
- invitees: [user_id]
- agenda items: [agenda]
- team: team_id
- start: timestamp
- end: timestamp

### Agenda (nested in meeting)
- title
- description
- notes
- task items: [task_id]

### Task
- name
- descirption
- due: timestamp
- assignees: [user_id]
- status: int
- team: team_id
- meeting: meeting_id
- agenda: agenda_id