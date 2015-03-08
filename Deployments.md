### Deploying to Heroku
[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)

#### Basic Setting
- Click heroku button in the above, and click `Deploy for Free` to create a new application on heroku.
    - It will show the free plan for `Mailgun` and `Redis To Go` as Add-ons.
- Once the app was successfully deployed, click `make your first edit` to start configuring the application.
- Click `Settings` menu and `Reveal Config Vars` and then click `Edit` button to specify the following configuration variables.
    - `REDIS_URL`: Put same value as preconfigured `REDISTOGO_URL` variable.

#### E-mail Notification Setting (Optional)
Configure the following `Config Variables` as similar way as the above `REDIS_URL`.

- `MAILGUN_DOMAIN`: Domain setting parameter for the mailgun.
    - You may find the value by opening `Mailgun` addon menu (Addons are listed in the `Resources` menu of heroku setting page).
- `MONO_TIMER_EMAIL`: Put email address to which you want to send the notification email.

#### Pushover Notification Setting (Optional)
In order to receive pushover notification, signup at https://pushover.net/ and obtain API Key and User Key.
Then, configure the following `Config Variables` as similar way as the above `REDIS_URL`.

- `PUSHOVER_API_KEY`: API Token/Key assigned for the Pushover application.
- `PUSHOVER_USER_KEY`: User key for the Pushover.
