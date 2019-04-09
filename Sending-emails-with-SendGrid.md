Using SendGrid package for Node: https://github.com/sendgrid/sendgrid-nodejs
Make sure to run `npm install` to add the package once it's added to the application.
You'll also need to add the SendGrid API key to your `.env` file. Ask James for this.

We're using "dynamic transactional templates" in SendGrid. For these templates, the entire email template is built in SendGrid and we just pass the data that changes and the recipient's information to SendGrid via the API.

Build the message objects like so:
## Meeting summaries
```js
const msg = {
  "from":{
    "name":MEETING CREATOR NAME
    "email":MEETING CREATOR EMAIL
  },
  "personalizations":[
    {
      "to":[
        {
          "name":ATTENDEE NAME
          "email":ATTENDEE EMAIL
        },
        {
          "name":ATTENDEE NAME
          "email":ATTENDEE EMAIL
        }
      ],
      "dynamic_template_data":{
        "date":MEETING DATE AS PREFORMATTED STRING,
        "time":MEETING TIME AS PREFORMATTED STRING,
        "invitees": [{
          "name": "Tommy Trojan",
          "username": "trojan.echo",
          "email": "trojan@usc.edu",
          "avatar": 
        }, {
          "name": "Mars Tan",
          "username": "mars.tanjx",
          "email": "jianxuat@usc.edu",
          "avatar": null
        }],
        "agenda_items":[
          {
            "id": "",
            "title": "",
            "description": "",
            "notes": "",
            "tasks": [{
              "id": 1,
              "name": "Finish A11",
              "description": "need to finish",
              "due": 1553479225106,
              "status": 1,
              "assignees":[{
                "name": "Tommy Trojan",
                "username": "trojan.echo",
                "avatar": "https://randomuser.me/api/portraits/thumb/women/65.jpg"
              }, {
                "name": "Mars Tan",
                "username": "mars.tanjx",
                "avatar": "https://randomuser.me/api/portraits/thumb/men/62.jpg"
              }],
              "team":{
                "id": 1,
                "color":"blue",
                "name": "Team Echo",
                "description": "This team isn't even real.",
                "members": [{
                  "name": "Tommy Trojan",
                  "username": "trojan.echo",
                  "avatar": "https://randomuser.me/api/portraits/thumb/women/65.jpg"
                }, {
                  "name": "Mars Tan",
                  "username": "mars.tanjx",
                  "avatar": "https://randomuser.me/api/portraits/thumb/men/62.jpg"
                }]
              }
            },
            ETC. FOR EACH TASK
          ]
        },
        ETC. FOR EACH AGENDA ITEM
      ],
    }
  }
],
"template_id":TEMPLATE_ID - ASK JAMES
};
```

## Team invite codes
```js
const msg = {
  "from":{
    "name":"Mars Tan"
    "email":"jianxuat@usc.edu"
  },
  "personalizations":[
    {
      "to":[
        {
          "name":NEW MEMBER NAME
          "email":NEW MEMBER EMAIL
        }
      ],
      "dynamic_template_data":{
        "team":{
          "id": 1,
          "color": TEAM COLOR,
          "name": TEAM NAME,
          "description": TEAM DESCRIPTION,
          "members": [{
            "name": "Tommy Trojan",
            "username": "trojan.echo",
            "avatar": "https://randomuser.me/api/portraits/thumb/women/65.jpg"
          }, {
            "name": "Mars Tan",
            "username": "mars.tanjx",
            "avatar": "https://randomuser.me/api/portraits/thumb/men/62.jpg"
          }]
        },
        "invite_code":INVITE CODE,
        "inviter":{
          "name": NAME OF PERSON WHO INVITED,
          "username": nullable,
          "email": nullable,
          "avatar": IMAGE OF PERSON WHO INVITED
        }
      }
    }
  ],
  "template_id":TEMPLATE_ID - ASK JAMES
};
```