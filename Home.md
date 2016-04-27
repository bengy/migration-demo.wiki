### API 

#### User API
```coffee
# Create User
api/v1/user [post]
{
   "name": "bär"
   "lang": "german"
}

response: 200, object Array
[{
   "status": "done" | "taken"
}, 
{
   "userId": "1"
}]

# Update User
api/v1/user [post]
{
   "clientId":"1"  #clientId in post triggers update
   "name": "bär"
   "lang": "arabic"
}
response: 200, object
{
   "status": "updated"
}

# Get Users
api/v1/users [get]
response: 200, object Array
[{
   "clientId":"1"  
   "name": "bär"
   "lang": "arabic"
},
{
   "clientId":"2"  
   "name": "hase"
   "lang": "german"
}]

# Get User
api/v1/user/1 [get] #1 is userId

response: 200, object
{
   "clientId":"1"  
   "name": "bär"
   "lang": "arabic"
}

# Delete User
api/v1/user/1 [delete] #1 is userId
response: 200, object
{
   "status":"deleted" | "null" #null if id wasn't found
}
```


#### Events API
```coffee

# Fetch events
api/v1/events?lang=de&from=1425780061&until=1425956461 [get]
api/v1/events?lang=de&from=1425780061&limit=8 [get]
api/v1/events?lang=de&limit=8 [get]
api/v1/events?lang=de [get]

response: 200, array
[
 {
   "eventId": "1"
   "name": "Playstation"
   "desc": "Games and More in the Gemeinschaftshaus"
   "from": 0000 # utc epch in ms
   "to": 0000 # utc epch in ms
 }
]

#Fetch event
api/v1/event/1 [get] #1 is eventId
response: 200, object
 {
   "eventId": "1"
   "name": "Playstation"
   "desc": "Games and More in the Gemeinschaftshaus"
   "from": 0000 # utc epch in ms
   "to": 0000 # utc epch in ms
 }

#Post event
api/v1/event [post]
 {
   "name": "Footbal"
   "desc": "Footballsession at the midtown-court"
   "from": 1425780061 # utc epch in ms
   "to": 1425956461 # utc epch in ms
 }
response: 200, object
[{
   "status": "done"
},{
   "eventId": "1"
}]

#Update event
api/v1/event [post]
 {
   "eventId": "2" # eventId triggers update
   "name": "Footbal"
   "desc": "Footballsession at the Olympiastadion"
   "from": 1425780061 # utc epch in ms
   "to": 1425956461 # utc epch in ms
 }
response: 200, object
{
   "status": "updated" | "null" # null if id was not found
}

# Delete Event
api/v1/event/1 [delete] #1 is eventId
response: 200, object
{
   "status":"deleted" | "null" #null if id wasn't found
}
```

#### Requests API
```coffee

# Create Request
api/v1/request [post]
{
   "title": "Fahrrad gesucht",
   "desc": "Wir suchen ein Fahrrad für einen Flüchtlingsvater...",
   "user": "Agi",
   "replyTo" : "894678234" #RequestId
}

response: 200, object Array
[{
   "status": "done" | "null"
}, 
{
   "requestId": "32987234" #RequestId
}]

# Update Request
api/v1/request [post]
{
  "title": "Fahrrad gesucht",
   "desc": "Wir suchen ein Fahrrad für einen Flüchtlingsvater...",
   "user": "Agi",
   "replyTo" : "894678234" #RequestId
}
response: 200, object
{
   "status": "updated" | "null" | "no cycles" # no cycles if requestId==replyTo.requestId 
}

# Get Requests
api/v1/requests [get]
response: 200, object Array
[{
   "requestId" : "324234"
   "title": "Fahrrad gesucht",
   "desc": "Wir suchen ein Fahrrad für einen Flüchtlingsvater...",
   "user": "{"userId":...}",  # Nested User as Json | null
   "replyTo" : "{"requestId":...}" # Nested Request as Json | null
},
{
   "requestId" : "324234"
   "title": "Fußball gesucht",
   "desc": "Wir suchen ein Fußball für einen Flüchtlingsvater...",
   "user": "{"userId":...}",  # Nested User as Json | null
   "replyTo" : "{"requestId":...}" # Nested Request as Json | null
}]

# Get Request
api/v1/request/1 [get] #1 is requestId

response: 200, object
{
   "requestId" : "324234"
   "title": "Fußball gesucht",
   "desc": "Wir suchen ein Fußball für einen Flüchtlingsvater...",
   "user": "{"userId":...}",  # Nested User as Json | null
   "replyTo" : "{"requestId":...}" # Nested Request as Json | null
}

# Delete Request
api/v1/request/1 [delete] #1 is requestId
response: 200, object
{
   "status":"deleted" | "null" #null if id wasn't found
}

```

#### Info API
```coffee
# Create Info
api/v1/info [post]
{
   "content": "<a>This is <b>HTML</b> code<a>"
}

response: 200, object Array
[{
   "status": "done"
}, 
{
   "infoId": "1"
}]

# Update Info
api/v1/info [post]
{
   "infoId":"1"  #infoId in post triggers update
   "content": "<a>This is <b>HTML</b> code<a>"
}
response: 200, object
{
   "status": "updated"
}

# Get Infos
api/v1/infos [get]
response: 200, object Array
[{
   "infoId":"1"  
   "content": "<a>This is <b>HTML</b> code<a>"
   "timestamp": "23443543" #Epoch time when info was created - set in backend
},
{
   "infoId":"2"  
   "content": "<a>This is <b>HTML</b> code<a>"
   "timestamp": "4562456" #Epoch time when info was created - set in backend
}]

# Get Info
api/v1/info/1 [get] #1 is infoId

response: 200, object
{
   "infoId":"1"  
   "content": "<a>This is <b>HTML</b> code<a>"
   "timestamp": "4562456" #Epoch time when info was created - set in backend
}

# Delete Info
api/v1/info/1 [delete] #1 is infoId
response: 200, object
{
   "status":"deleted" | "null" #null if id wasn't found
}
```


### Git 
```bash
_
|-master            #
|-frontend          # frontend folder
|-frontend-build    # frontend with www/build not ignored
```

### Folder structure

### Ionic
[Ionic Introduction](http://ionicframework.com/docs/v2/getting-started/installation/) 
```
# Deps 
# install node, npm

# then...
npm install -g ionic@beta

# install the dependencies.
npm install

# Run in dev mode
ionic serve --platform android

# Make app
ionic platform add ios
ionic build ios
```