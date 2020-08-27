# Auth.json

Remember that folder you extracted in the download section? It's time to navigate inside it. Should look something like this -

![](https://i.ibb.co/QmgYdfV/Capture.png)

Right click anywhere in the white space, and select New --> Text Document.

![](https://i.ibb.co/7C9QQvs/Capture.png)

Name it to auth.json and select yes on the popup -

![](https://i.ibb.co/0QdFrBq/Capture.png)

If you do not get the warning popup, or you can't see the file extensions of files, then you need to enable viewing for it. Be default it is disabled on windows computers. You can watch how to enable it [here](https://www.youtube.com/watch?v=PoTah9YBG2Y).

![](https://i.ibb.co/hLycrvV/Capture.png)

With the file created, right click on it and select Edit with Notepad or Notepad++, whichever you prefer -

![](https://i.ibb.co/xg2r3qX/Capture.png)

Copy the following code, and paste it into the file -

```
{ 
	"token": "PASTE YOUR TOKEN HERE" 
}
```

Now save the file and you are ready to launch your bot!

# Hosting the Bot

First thing is first, you are going to need to download a couple of things and make sure they are installed properly before you begin this next section. You may need to restart your computer after the installs are done to make sure everything is working.

1. [Node JS](https://nodejs.org/en/) - You need this as it's the language we coded the bot in.
2. [PM2](https://pm2.keymetrics.io/) - You need this to make hosting the bot incredibly easy and reliable.


You may need to use Google if you are stuck installing them, or feel free to come to our [Discord server](https://discord.gg/vZ7KMAe) and ask for help. With those install continue on by navigating to your bot folder, and holding down SHIFT on your keyboard while right clicking in some empty space of the folder. Then navigate to Open Command Window Here -

![](https://i.ibb.co/djWNR8C/Capture.png)

Type the following into the command window that opens -

```
pm2 start app.js
```

![](https://i.ibb.co/0DXz7Bt/Capture.png)

You should see the Console start to move and do stuff, when it's done it should look like this if everything went ok -

![](https://i.ibb.co/CKBLBSZ/Untitled.png)

# That's a wrap!

Head over to our last page for some pats on the back!