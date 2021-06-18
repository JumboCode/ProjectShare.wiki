# Deploy Notes

## Frontend

Start steps in the repository's root folder. 

1. Set up dyno for frontend. 
```
heroku create tufts-project-share-2021
```
2. Set buildpack for React app. Do this as a separate step from Step 2, because `heroku` won't be able to detect that the project is a React app (since the React app is located at `/frontend`) and will fail on creation if the commands are combined. 
```
heroku buildpacks:set mars/create-react-app
```
3. Push changes to heroku, choosing the `frontend` folder to push changes from. If working from another branch, `git checkout` into that branch first, then run the command below. Note that in normal cases, when you're not using `git subtree`, you'll actually specify the alternate branch in the command (like `git push heroku test_branch:master`) but we won't do that here.
```
git subtree --prefix frontend push heroku master
```

## Backend

1. Now, we'll set up the other backend dyno. To do this, we'll need to set up two different heroku remotes in the same git repository. Run below:
```
  heroku git:remote --remote heroku-backend -a tufts-project-share-backend
  heroku git:remote --remote heroku-frontend -a tufts-project-share-2021
```
Note that onwards, you'll have to use `heroku-frontend` as the remote when pushing to the frontend dyno (where we had been using simply `heroku` in the previous steps).

2. Add postgres to the heroku dyno.
```
  heroku addons:add heroku-postgresql:hobby-dev --remote heroku-backend
```

***

### Configuring Django
3.1 Install `django-heroku`, `gunicorn`, `dj-database-url`:
```
pipenv install django-heroku
pipenv install gunicorn
pipenv install dj-database-url
```
3.2 Add a Procfile to backend's root folder (`/backend`). Name it `Procfile`.
```
web: python3 manage.py runserver 0.0.0.0:$PORT --noreload
```
3.3 In `settings.py`, import `django-heroku` and then put this at the very bottom of the file:
```
import django_heroku
...
django_heroku.settings(locals())
```
3.4 In `settings.py`, set up the database configuration so that it reads in Postgres's database settings. This is easily accomplished with `dj-database-url`, as below. This will read from the `DATABASE_URL` environment variable that Heroku automatically exports for us (after Step 2) and set things up. Make sure to have separate code that configures the `DATABASES` setting for local environments.
```
DATABASES = {'default': dj_database_url.config()}
```
3.5. (Optional) Set environment variables like so. This can be helpful for the separation of local/production settings in the above step. 
```
  heroku config:set DJANGO_DEBUG=False --remote heroku-backend
```
***
4. Sync up databases, by first dumping the contents of the locally running Postgres instance. Then, import it into heroku. To import it into Heroku, upload the dumped database file to somewhere public. (If using dropbox, copy the public link of the file then replace the `www` in the URL with `dl`). 
```
pg_dump -Fc --no-acl --no-owner -h localhost -U <DB_USERNAME> <DB_NAME> > mydb.dump
heroku pg:backups:restore <LINK_TO_DUMPED_DB>  DATABASE_URL --remote heroku-backend 
```

### Update The Deployment
1. Checkout to branch `deploy` and pull from master. 
```
git checkout deploy
git pull origin master
```
2. Update both heroku dynos:
```
git subtree --prefix backend push heroku-backend master
git subtree --prefix frontend push heroku-frontend master
```
3. Remember to update the database (step 4 above) as needed. 