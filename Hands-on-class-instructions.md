###Heroku Set-up (pre-work)

1. Create Heroku account.

2. Add credit card (for mLab add on).

3. Download CLI.

4. Run the command `heroku login` in terminal and enter your creds to test.

###Deploy Parse Server

1. Just hit this button:

    [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

2. Fill in an app name.

3. Change the server url to match your app name. It should look like `https://<your-app-name>.herokuapp.com/parse`. Leave all other defaults for now.

4. Hit "Deploy for free". Wait a bit.

5. Hit "View". You should see a message "Welcome to your Parse Server!".

###Test it out

5. Back in Heroku, hit "Manage App".

6. Go to the provided Parse test page at `https://<your-app-name>.herokuapp.com/test`. You should be able to click through the steps.

7. Check out the Parse.Objects that were created behind the scenes. Heroku dash board, click on the mLab add on. You should see the Object classes, and you should see the `GameScore` object that was created when you clicked through the test steps.

###Set up Heroku deployment

6. Go to the "Deploy" tab.

7. Clone the parse-server-app repo so that you can do local development:
    > NOTE: There is a way to do steps 8 and 9 together using the Heroku CLI, but it seems to not work...)

    1. Go to the [main page of this repo](https://github.com/aac5ts/parse-server-app).
    
    2. Hit `Clone or Download` and copy the URL.
    
    3. On the command line, navigate to where you want to clone the repo, then:
        ```
        $ git clone <repo-url>
        $ cd parse-server-app
        ```
        *The repo should be here now.*
8. Set up deployments - you have 2 options: `Heroku Git CLI` and `Github`.

    [**Heroku CLI Deployment**](https://github.com/aac5ts/parse-server-app/wiki/Heroku-CLI-deployment-set-up)

    [**GitHub Deployment**](https://github.com/aac5ts/parse-server-app/wiki/GitHub-deployment-set-up) 

###Group Chat
    