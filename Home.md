API 

```coffee
api/v1/init-user [post]
{
   "userId": "bär"
   "sprache": "deutsch"
}

200
{
   "status": "done" | "taken"
}

api/v1/events?lang=de [get]

200
[
 {
   "name": "Test"
   "from": 0000 # utc epch in ms
   "to": 0000 # utc epch in ms
 }
]

```