Welcome to the Strava-API-Steps wiki!

To access all your data in strava, first you gotta create a strava application.

Make sure you are logged into strava and visit this link: https://www.strava.com/settings/api

Then, you will want to fill out all the application details, which don't really matter for what we are doing

Here's what it should look like:
![image](https://github.com/user-attachments/assets/17ac7c36-69cc-46fb-9699-504c78bf8a91)
Now you can hit create.

You should then see this:
![image](https://github.com/user-attachments/assets/da12c807-d60b-40f1-a8fc-e34e48ff3e6d)
Just upload some random image.

Now, you should see this:
![image](https://github.com/user-attachments/assets/a15fbc5a-17dd-4ca0-a1d0-9535720bc446)

Because you have access to your client id and client secret, it's time to move to the next step.

Look for the "INSERT_CLIENT_ID_HERE" in the link below:
http://www.strava.com/oauth/authorize?client_id=INSERT_CLIENT_ID_HERE&response_type=code&redirect_uri=http://localhost/exchange_token&approval_prompt=force&scope=activity:read_all

Modify the link so that your actual client id is there instead

For example, using a fake client id, it should look like this for me:
http://www.strava.com/oauth/authorize?client_id=12345&response_type=code&redirect_uri=http://localhost/exchange_token&approval_prompt=force&scope=activity:read_all

Paste this into google and press enter.

You should see this:
![image](https://github.com/user-attachments/assets/b26c1be3-f2ac-406e-90e3-a104c2ea21e5)

Click on authorize.

You should then see an error, which is normal.

![image](https://github.com/user-attachments/assets/9e8435c4-b4fc-4ebc-8b4b-6d7c23424f4e)

Look at your url. 
You should see your code:
![image](https://github.com/user-attachments/assets/835fa1bf-8b03-4ce9-b2ad-7283f9665261)

Copy that code and save it in a google doc or somewhere. It's only valid temporarily because of the oauth procedures, so don't think about reusing it.

Go to postman.com and sign up for free.
After you are all done, you should arrive at this page and you should click on this button:
![image](https://github.com/user-attachments/assets/b5b741d7-ccef-42b0-8064-f6f2236743a6)

I need you to first do two things:
1. Change the command from GET, to POST
2. Paste in this link onto the URL box
Should look like this:
![image](https://github.com/user-attachments/assets/fdce843f-4517-406c-ac93-777dce978be2)

Then, in the boxes below, for the values, type in "client_id", "client_secret", "code", "grant_type" onto separate rows
Then, go back to strava.com/settings/api to find your "client_id" and "client_secret". Paste in those values into the value column
Then, for the code, paste in the code you saved earlier
Then, for the grant_type, paste in "authorization_code"
Should look like this, and double check:
![image](https://github.com/user-attachments/assets/b190f43c-2925-4785-a4e9-dbdc5f806fc9)
Click send.
You should see this after the send:
![image](https://github.com/user-attachments/assets/c52438d1-7d99-4ae1-a722-53fd1fa4ed8e)
If it didn't work, then you took too long on the previous step and you need to get a new code, so you pretty much just have to restart everything but do it faster.
If it did work, then copy the access token and save it somewhere, like a google doc or something
The final step is to copy this:
![image](https://github.com/user-attachments/assets/68b8b0cd-10bf-46c1-bf05-660e1da861a3)
1. Change the method from POST to GET, because we are getting data now
2. Change the URL to this: https://www.strava.com/api/v3/athlete/activities?
3. Type in access_token into the key, and the saved access token you got from the previous step into the value.
4. Click send, and it should work.




