## Install Postgres

#### MacOS

You should already have `brew` installed from our initial set up at the beginning of the year. 
1. Run `brew install postgresql`

#### Windows

You should be able to follow these instructions. 

https://www.postgresqltutorial.com/install-postgresql/

## Set Up Postgres 

1. Run `postgres -V` to check that it was properly installed. You should see a version number.
2. Set up a user `createuser projshare_test_user --createdb`.
3. make a database `createdb projshare_backend -U projshare_test_user`.
4. Install new dependencies using `pipenv install`.
5. Migrate the django project, now that we've set up a new database. Run `pipenv run python3 manage.py migrate`. Make sure you are in the backend folder.
6. Make sure you've set up your environment variables (https://github.com/JumboCode/ProjectShare/wiki/Adding-Environment-Variables).
7. Load the test data: `pipenv run python3 manage.py loaddata data_for_test.json`

### Troubleshooting

#### You get an error about "could not connect to database template1" (Mac)

You might need to manually start the Postgres server. Try: `pg_ctl -D /usr/local/var/postgres start && brew services start postgresql`

#### You have a problem installing `psycopg2`.  (Mac)

Please try `pipenv install` after each of these just to see what fixes your problem.

- You might need to make sure that XCode Command Line Tools are installed. Try: `xcode-select --install`
- You might need to install OpenSSL: `brew install openssl`
- You might need to set compiler flags for your openssl version: 
```
export LDFLAGS="-L/usr/local/opt/openssl/lib"
export CPPFLAGS="-I/usr/local/opt/openssl/include"
```

Reference: https://stackoverflow.com/questions/26288042/error-installing-psycopg2-library-not-found-for-lssl

#### You have a problem installing/setting up Postgres itself (Mac)

Try the installation using the Postgres app: https://postgresapp.com/. I tested it myself and the setup seemed pretty smooth. 


