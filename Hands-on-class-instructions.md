###Heroku Set-up (pre-work)

1. Create Heroku account.

2. Add credit card (for mLab add on).

3. Download CLI.

4. Run the command `heroku login` in terminal and enter your creds to test.

###Deploy Parse Server

1. Just hit this button:

    [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

2. Fill in an app name.

3. Change the server name to match your app name. Leave all other defaults for now.

4. Hit "Deploy for free". Wait a bit.

5. Hit "View". You should see a message "Welcome to your Parse Server!".

###Test it out

5. Back in Heroku, hit "Manage".

6. Go to the provided Parse test page. You should be able to click through the steps.

7. Check out the Parse.Objects that were created behind the scenes. Heroku dash board, click on the mLab add on. You should see the Object classes, and you should see the `GameScore` object that was created when you clicked through the test steps.

###Group Chat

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

    **Heroku Git CLI**
    1. Add Heroku as a remote to your local git repo:
        
        ```
        $ heroku git:remote -a <your-app-name>
        $ git remote -v
        ```
      *You should see your Heroku remote in the list*

    2. Make a change to your code to test deployment. Navigate to base directory of your local repo. Open the file `index.js` in a text editor of your choice. On line `36` change the message that is displayed on the landing page of your Parse Server. Maybe change it to `"Welcome to <your name>'s Parse Server!"`

    3. Commit your changes:

        ```
        $ git add .
        $ git commit -m "your commit message here"
        ```

    4. Deploy your changes to Heroku by pushing your committed changes to the `master` branch of your `heroku` remote:

       ```
       $ git push heroku master
       ```
      *You should see the console output from the build*

    5. Once the build succeeds, make sure it worked. Go to `http://<your-app-name>.herokuapp.com`. You should see the landing page with your updated message.
    
    **Github deployment**
  
    1. In Github, create a new blank repository. Name it whatever you want, maybe `<your name>s-parse-server-app`.

    2. Copy the new repo's url.

    3. From the command line, in the base directory of `parse-server-app`:

        ```
        $ git remote add <pick a remote name> <url of remote repo you just created>
        $ git push -u <remote name> master
        ```
        *You should see your code in Github in your new remote repo.*

    4. Connect your new remote to Heroku. In the Heroku dashboard for your app, under `Deploy`, select `Github - Connect to GitHub`. Search for your new remote repo, and click `Connect` when it pops up. You can now use either *Manual* or *Automatic* deploys.
        
        **Manual**
        
        When you push changes from your local repo to this remote - you can then hit `Deploy Branch` from the `Deploy` page in the Heroku dashboard. This will deploy the specified branch to Heroku.
        
        **Automatic**
        
        When you push changed from your local repo to this remote and the specified branch, the changed will automatically be deployed to Heroku.

    5. Make a change to your code to test deployment. Navigate to base directory of your local repo. Open the file `index.js` in a text editor of your choice. On line `36` change the message that is displayed on the landing page of your Parse Server. Maybe change it to `"Welcome to <your name>'s Parse Server!"`

    6. Commit your changes:

        ```
        $ git add .
        $ git commit -m "your commit message here"
        ```
     
    7. Push your changes to your remote:

       ```
        $ git push <remote name> master
        ```

    7. Deploy to heroku from the dashboard (if you use Automatic deploys, it should have already deployed).

    8. Once the build succeeds, make sure it worked. Go to `http://<your-app-name>.herokuapp.com`. You should see the landing page with your updated message.

###Client Side changes