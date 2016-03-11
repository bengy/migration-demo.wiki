URL to Heroku-Preview: [http://flucht.herokuapp.com](http://flucht.herokuapp.com)

A Heroku-Account linked to this project is needed to contribute to the preview.  To become a contributor mail [Tobias](mailto:toschill@htwg-konstanz.de).

To push Files to Heroku:

1. install heroku-toolbelt

2. Set login credentials ```heroku login```

3. Create git remote ```heroku git:remote -a flucht```

4. Push to Heroku ```git subtree push --prefix backend heroku master``` from project root.


During development you can reset the DB with ```heroku pg:reset DATABASE_URL``` -> be careful this destroys all the Data saved in the DB.