URL to Heroku-Preview: [http://flucht.herokuapp.com](http://flucht.herokuapp.com)

To push Files to Heroku:

1. install heroku-toolbelt (brew)

2. Set login credentials ```heroku login```

3. Create git remote ```heroku git:remote -a flucht```

4. Push to Heroku ```git subtree push --prefix backend heroku master``` from project root.
