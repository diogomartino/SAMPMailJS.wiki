# HOW TO SETUP

### sampmail.js

Edit the file and change the configuration settings. 

* ###### localIP: Your host IP. If you are using a VPS, set up your external IP. 
* ###### port: The port you want your script to listen.
* ###### httpPassword: Make sure it is the same password as you have on your include define.
* ###### google_Account: The account you will be sending emails from.
* ###### google_ClientID, google_ClientSecret, google_RefreshToken: Please see [How to setup GMAIL API](https://github.com/bruxo00/SAMPMailJS/wiki/How-to-setup-GMAIL-API) to get these.
* ###### detailedDebug: When set to 1, prints the sent emails on console.

To run the script, navigate to the folder and simply execute it using **node sampmail.js**

The script was only tested with the version **v10.3.0**, it may not work with an older version of NodeJS.


### sampmailjs.inc

* ###### SAMPMAILJS_URL: The IP/Hostname:PORT if your NodeJS script.
* ###### SAMPMAILJS_PASSWORD: Make sure it is the same as your .js script.
* ###### SAMPMAILJS_CONSOLELOG: When set to 1, it will log some informations on your server console.
* ###### SAMPMAILJS_MAXPOSTDATA: The cell size of the variable that holds the email information that will be sent to the script. It really depends on your use. If you are only using templates and sending a low char count email, you can lower this number. If you are sending big emails, you will need to set it higher, however, it's not recommended to use more than 2048. Use templates to optimize your emails.


### strlib.inc

Make sure you have **strlib.inc** installed. You can download it from [here](https://github.com/oscar-broman/strlib).


### NodeJS Packages Dependencies

With NodeJS installed, open the command line and run these commands:

> npm install nodemailer --save

> npm install http --save

> npm install url --save

> npm install fs --save