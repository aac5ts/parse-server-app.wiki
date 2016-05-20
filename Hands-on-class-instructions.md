###Heroku Set up (you should have done this before the class)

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

5. Back in Heroku, hit "Manage".

6. Go to the "Deploy" tab.

7. Clone the Heroku repo so that you can do local development and deployment:

    *Login to Heroku*

    ```
    $ heroku login
    ```
   
    *Clone your app source code to your local machine*

    ```
    $ heroku git:clone -a <your-app-name>
    $ cd <your-app-name>
    ```

8. Test it out!
    

###Client Side changes