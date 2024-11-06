# Google Auth
1. Go to [Google Developer Portal](https://console.developers.google.com/apis/credentials)

2. Create and Retrieve Google Oauth2 credentials

3. Go to the Authorized section like in the screenshot below
![Screenshot 2024-11-06 195145](https://github.com/user-attachments/assets/959fd8c2-ab08-4da5-844c-144e48d9e11f)

4. Add a new Redirect URL and enter the following url (replace with your domain)
```
https://panel.example.com/auth/login/google/redirect
```

5. Click Save and Copy your Client ID and Client Secret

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

5. Click Save and Copy your Client ID, to see your Client Secret, you must click on "Reset Secret"

6. Go to your panel -> admin -> helionix -> authentication setting -> and paste in the following values on Discord Authentication

Click save button, and you're done.