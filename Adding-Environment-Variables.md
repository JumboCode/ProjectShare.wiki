### What is an environment variable?

Sometimes there are pieces of information that differ based on each developer’s specific computer/setup (eg, database username, or database name from our postgres installation). There can also be pieces of information that shouldn’t be uploaded to the github repository (eg, passwords). We still have to use these pieces of information in our code, so what we do is we declare these pieces of information as variables (“environment variables”) and put them in specific files that don’t get pushed to the repository.

### Instructions on adding your environment variables: Backend

1. Download the file called "backend env variables" from our Slack channel. 
2. Put it in the `backend` folder.
3. Rename the file to `.env`. It must be this name _exactly_. Note that the filename starts with a period. Note also that the filename doesn't have an extension like `.txt`. You might get a warning about how these file names are reserved for "system files." If you have a hard time renaming the file, try doing it in your IDE (right-click on the file in your IDE window and rename).
4. Open the .env file in your IDE and fill in the variables to your postgres set up. If you used the exact same names as I did in our postgres instructions, you shouldn't have to change anything. But I know that some postgres installations default to using your computer's username as the database username, so if that's the case for you then fill that out.
5. Restart the Django server (`pipenv run python3 manage.py runserver`). It should print something like this (note the first line):
```
Loading .env environment variables…
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
February 10, 2021 - 14:42:35
Django version 3.1.6, using settings 'drf_project.settings'
Starting development server at http://127.0.0.1:8000/
```
Try restarting it a few times if it doesn't come up immediately. 

### Instructions on adding your environment variables: Frontend
1. Download the file called "frontend env vars" from our slack channel.
2. Put it in the `frontend` folder.
3. Rename the file to `.env`. Same thing applies as Step 3 from the Backend instructions; make sure the filename is exact.
4. Restart your React development server. We used environment variables to load an API key for the interactive map, so you should be able to see a working map in the Post component.
