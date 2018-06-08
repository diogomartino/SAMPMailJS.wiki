# How to setup GMAIL API

1. Go to Google Console API and create a new project [HERE](https://console.cloud.google.com/projectcreate).
2. Select the project you just created
3. Go to the APIs dashboard [HERE](https://console.cloud.google.com/apis/dashboard).
4. On the left side, click on **CREDENTIALS**.
![1](https://i.gyazo.com/d66b9a2488f694a4c91f7e945181d5bf.png)
5. Click on **OAUTH Consent Screen**, change your product name to the one you like and hit **SAVE**
![2](https://i.gyazo.com/7af3c5e519ec6041759c03a120ddcc52.png)
6. Click on **Credentials > Create Credentials > OAuth Client ID**
![3](https://i.gyazo.com/815d5b7f660edceb2a31b1f49507adab.png)
7. Choose **Web Application**, and in the last field enter **https://developers.google.com/oauthplayground**, and hit  **CREATE**.
![4](https://i.gyazo.com/f5efad293ed827b1a52f46dbfcbd0d5c.png)
8. Save your Client ID and your Client Secret somewhere, we will need it later.
9. Go to [https://developers.google.com/oauthplayground/](https://developers.google.com/oauthplayground/)
10. On the top right side, click on the settings button, then click on **Use your own OAuth credentials** and paste your Client ID and your Client Secret. On the left, right by the **Authorize APIs** paste **https://mail.google.com**.
![5](https://i.gyazo.com/62ca945c2700951f98dbfa6321a2135c.png)
11. Click on **Authorize APIs**. If some error pops up, go back to step 7 and make sure in the end of the url in the last field there is no slash (/). If there is, remove the URL and add again without the slash.
12. In some browsers, there will be a warning telling you that your app is not validated. Ignore that warning and carry on logging in your Google account.
13. After your authorization, you will be redirected to the same page as before, then click on **Exchange Authorization code for tokens**
14. Click on **Step 2**, and save your Refresh Token somewhere, you will need it later.
![6](https://i.gyazo.com/11911fc95210c954febfd9e763489148.png)

No fim de tudo, devem ter:
* Client ID
* Client secret
* Refresh Token