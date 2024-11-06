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