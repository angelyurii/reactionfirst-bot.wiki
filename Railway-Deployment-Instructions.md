If you intend to use the hosting service [Railway](https://railway.app), then this guide is for you. It's reliable and stable, and the bot uses barely any resources.

## **MAKE SURE YOU HAVE READ ALL THE STEPS LISTED HERE WHILE SETTING UP THE BOT. ONE MISSED STEP WILL RETURN ERRORS.**

### 0) Set up the bot

Before we even install anything, we need to create the bot application. Go to [Discord's developer page](https://discord.com/developers), sign in to your Discord account, and create an application. The button will be located at the top right of the webpage next to your user icon:
![Location of the New Application button.](https://i.vgy.me/wcyUwm.png)

With our new bot application set up, we need to invite the bot to the server. In the General Information tab on the left, copy the Client ID:
![Presentation of the application ID.](https://i.vgy.me/o3LFd3.png)
This is a public ID and you can freely share it with others, since there is no adverse damage to sharing it.

Next, click on the **Bot** tab button on the left side of the screen and make a bot application. It will inherit the icon and name of the main application by default, but you can always change it later. We'll get our token after we invite the bot to our server.

Use the link below to open the invite menu for your new bot. **REPLACE `BOT-ID-HERE` WITH THE CLIENT ID YOU JUST COPIED EARLIER. DO NOT REMOVE ANY TEXT BEFORE OR AFTER `BOT-ID-HERE`.**

```sh
https://discord.com/oauth2/authorize?client_id=BOT-ID-HERE&permissions=274878196800&scope=applications.commands%20bot
```

Next, we need the bot token. Go to the **Bot** tab, and underneath the bot username, reset your bot's token and copy it by clicking the **Copy** button. Save the token for later because you'll need it.

![Steps showing how to get your bot token.](https://i.vgy.me/9DxQyg.png)

## **DO NOT EVER SHARE YOUR BOT TOKEN WITH ANYONE; THIS IS YOUR ONLY WARNING. I AM NOT RESPONSIBLE FOR ANY DAMAGE CAUSED BECAUSE OF YOU LEAKING THE TOKEN. IF YOU ACCIDENTALLY LEAK IT, REGENERATE IT IMMEDIATELY.**

### 1) Register or log into [Railway](https://railway.app).

Visit [https://railway.app](https://railway.app), and click the Dashboard button at the top. Register for an account or log in with GitHub.

### 2) Fork the repository.

In the top banner on the right side of the screen, click the **Fork** button. This creates a psuedo-copy of the code to your GitHub profile, and in turns lists the repository as part of your codebase.

### 3) Create a new project.

In your Railway dashboard, click the `+ New Project` button. Click the `Deploy From Repo` button in the list. It'll appear at the top. Next, a list of repositories will appear. These are all the personal repos and forks that you have. Start typing `reactionfirst-bot` until you find your fork, then click it to use it. Select the `master` repository branch, DO NOT CREATE THE PROJECT YET, and continue to step 4.

### 4) Import your variables.

In the menu, click `Add Variables`. Environment variables consist of a name and a value – for example, `MY_VARIABLE=poggers`. Create two separate environment variables, and name them as such:

```sh
### name | value ###
TOKEN    | your-token-here
CLIENTID | bot-user-id
```

Once you've done that, you can now click the **Deploy** button to create the project.

### 5) Wait for the deployment to finish, and you're all set!

If the bot has any issues deploying, [open a new issue in the tracker](https://github.com/boxsux/reactionfirst-bot/issues/new).