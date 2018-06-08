# HOW TO USE IT [WITH TEMPLATES]

The templates are html files that are stored in the same folder as the NodeJS script, that can be used to optimize the email sending to your players. Instead of sending the whole .html file from your SAMP server to the NodeJS server, you can reduce the load of the game server by using templates, and only sending the essential. Let's see:

`SendEmail(name[], to[], subject[], text[], bool:isTemplate = false, templateName[] = "default.html")`

##### EXAMPLE

We have the **default.html** template, that is in the repository aswell. The template is [THIS ONE](https://github.com/bruxo00/SAMPMailJS/blob/master/default.html), and look like this:

**-----------------------------------------------------------------------------------------------**

  <img src='https://i.gyazo.com/cf4f68f94b939c99ccfd0d9f8f51976c.png' height="100" width="300">
  <br><br> Welcome to the server <b>PLAYERNAME</b>! Thank you for joining us!
  <br> Some information about you:
  <br> IP: PADDRESS
  <br> Register Date: DREG
  <br><br> Have fun! Visit us on https://github.com/bruxo00/SAMPMailJS

**-----------------------------------------------------------------------------------------------**

As you can see, there are several spots where you should be interested in chaning the contents, such as the **PLAYERNAME**, the **PADDRESS** and the **DREG**. Those values will be changed for the ones you wish. For that to happen, you will use a pre-defined text template that the NodeJS server can interpret and change accordingly. The template is:

**tag1:value1#tag2:value2#tag3:value3**

The script will find the text **tag1** in the template and will replace it with **value1**, then will find the text **tag2** and replace it with **value2**, find **tag3** and replace it with **value3**, and so on and so on. With this template, an example would be:

**PLAYERNAME:bruxo#PADDRESS:127.0.0.1#DREG:08/06/2018**

Using this code:

`SendEmail("It's me", "*************@gmail.com", "This is a subject test with template", "PLAYERNAME:bruxo#PADDRESS:127.0.0.1#DREG:08/06/2018", true);`

And the result would be this:

![Result](https://i.gyazo.com/3ac1bb843cf771560ce5e25c5030a7e2.png)

Here is a sample PAWN script that might be helpful to understand this:

	forward SendWelcomeEmail(playerid);
	public SendWelcomeEmail(playerid)
	{
		new string[128], pName[MAX_PLAYER_NAME], IP[16];

		GetPlayerName(playerid, pName, sizeof pName);
		GetPlayerIp(playerid, IP, sizeof IP);

		format(string, sizeof string, "PLAYERNAME:%s#PADDRESS:%s#DREG:07/06/2018", pName, IP);
 		SendEmail("SAMP MailJS Test", "playeremail@gmail.com", "Welcome to the server", string, true);

		return 1;
	}