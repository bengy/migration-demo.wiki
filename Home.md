### API 

```coffee
# Init API
# ==================
api/v1/init-user [post]
{
   "userId": "bär"
   "lang": "german"
}

response: 200, object
{
   "status": "done" | "taken"
}


# Events API
# ==================

# Fetch
api/v1/events?lang=de&from=2016-01-02&until=2016-03-31 [get]
api/v1/events?lang=de&from=2016-01-02&limit=8 [get]
api/v1/events?lang=de&limit=8 [get]
api/v1/events?lang=de [get]

response: 200, array
[
 {
   "name": "Test"
   "from": 0000 # utc epch in ms
   "to": 0000 # utc epch in ms
 }
]


# Chat API
# ==================

# Send
api/v1/message [post]
{
   from: ""
   to: ""
   title: ""
   content: ""
}
response: 200, object
{
   status: "success"|"failed" 
   statusMessage: "Error: error xy."
}

# Receive
api/v1/messages?for="user"&limit=8 [get]

response: 200, array
[
 {
   from: ""
   to: ""
   title: ""
   content: ""
 }
]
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