## Install Postgres

### MacOS

Please refer to this article if something doesn't make sense: https://www.codementor.io/@engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb

You should already have `brew` installed from our initial set up at the beginning of the year. 
1. Run `brew install postgresql`

### Windows

## Set Up Postgres 

1. Run `postgres -V` to check that it was properly installed. You should see a version number.
2. Set up a user `createuser projshare_test_user --createdb`.
3. make a database `createdb projshare_backend -U projshare_test_user`.
4. Migrate the django project, now that we've set up a new database.  `pipenv run python3 manage.py migrate`. Make sure you are in the backend folder.
5. Load the test data: `pipenv run python3 manage.py loaddata test_data.json`




