# Google Auth
1. Go to [Google Developer Portal](https://console.developers.google.com/apis/credentials)

2. Create and Retrieve Google Oauth2 credentials

3. Go to the Authorized section like in the screenshot below

![image](https://github.com/user-attachments/assets/225aa980-d754-4138-9dd4-437bf3d84412)

4. Add a new Redirect URL and enter the following url (replace with your domain)
```
https://panel.example.com/auth/login/google/redirect
```

5. Click Save and Copy your Client ID, to see your Client Secret, you must click on "Reset Secret"

6. Go to your panel -> admin -> helionix -> authentication setting -> and paste in the following values on Google Authentication

Click save button, and you're done.


# Discord Auth
1. Go to Discord [Developer Portal](https://discord.com/developers/applications)

2. Click on "New Application" and enter an Application Name and click save

3. Now open the newly made application, and go to the Oauth2 section like in the screenshot below
![image](https://github.com/user-attachments/assets/b62a40d7-7341-4fd1-b7ad-372e9ca5d302)

4. Add a new Redirect URL and enter the following url to redirect (replace with your domain)
```
https://panel.example.com/auth/login/discord/redirect
```

5. Click Save and Copy your Client ID and Client Secret

6. Go to your panel -> admin -> helionix -> authentication setting -> and paste in the following values on Discord Authentication

Click save button, and you're done.


# Github Auth
1. Go to [Github Developer](https://github.com/settings/developers)

2. Click on "New Application" and enter an Application Name

3. and go to the Oauth2 section like in the screenshot below
![image](https://github.com/user-attachments/assets/f0bff294-0f73-437c-b800-74e2228e25fe)

4. Add a new Redirect URL and enter the following url to redirect (replace with your domain)
```
https://panel.example.com/auth/login/github/redirect
```

5. Click Save and Copy your Client ID and Client Secret

6. Go to your panel -> admin -> helionix -> authentication setting -> and paste in the following values on Github Authentication

Click save button, and you're done.