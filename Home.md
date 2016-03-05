API 

```coffee
# Init API
api/v1/init-user [post]
{
   "userId": "bär"
   "lang": "german"
}

200
{
   "status": "done" | "taken"
}


# Events API
api/v1/events?lang=de&from=2016-01-02&until=2016-03-31 [get]
api/v1/events?lang=de&from=2016-01-02&limit=8 [get]
api/v1/events?lang=de&limit=8 [get]
api/v1/events?lang=de [get]

200
[
 {
   "name": "Test"
   "from": 0000 # utc epch in ms
   "to": 0000 # utc epch in ms
 }
]


# Chat API
api/v1/message [post]
{
   from: ""
   to: ""
   title: ""
   content: ""
}

api/v1/messages?for="user"&limit=8 [get]
[
 {
   from: ""
   to: ""
   title: ""
   content: ""
 }
]
```