This guide assumes that you're not familiar with any of this and won't be using it outside of this project

# Installing Node.js/nvm
You can get the recommended version of Node.js [here](https://nodejs.org/en/download), make sure you select the LTS (Long Term Support) version and download the windows installer.

Simply install it and you should be good to go. You can verify this by opening a command prompt and typing `node -v`, it should output the version number you downloaded before.

# Installing GitHub Desktop
Download from [here](https://github.com/apps/desktop), it'll make working with git much easier. You'll be prompted to log into your GitHub account when you launch the app.

# Cloning the repository
While you have GitHub Desktop open, to go **File -> Clone repository** (Or Ctrl+Shift+O). Select the AK5e project from the available list of repositories and **afterwards** change the local path at the bottom to `C:\Users\<user>\AppData\Local\FoundryVTT\Data\modules\ak5e` where `<user>` is the name of your account. If you don't know the name of your account, open the command prompt and type `whoami`. The name of your account will be everything after the slash.

Once you've cloned the repository, you can open it with **Repository -> Show in Explorer** (Or Ctrl+Shift+F) to find the files themselves.

# Initial setup
Open a command prompt with **Repository -> Open in Command Prompt** (Or Ctrl+\`) and type in `npm init`, this'll install the packages we're using. Afterwards you can run `npm run pack`, which'll package up the files into compendiums Foundry can work with. It should look something like this:

```
C:\Users\tanknut\AppData\Local\FoundryVTT\Data\modules\ak5e>npm run pack

> pack
> node ./utils/package.mjs pack

[00:52:32] Packaging compendium ak5e-arts
[00:52:32] Packaging compendium ak5e-bestiary
[00:52:32] Packaging compendium ak5e-character-origins
[00:52:32] Packaging compendium ak5e-classes-and-features
[00:52:32] Packaging compendium ak5e-items
[00:52:32] Packaging compendium ak5e-operator-skills
[00:52:32] Packaging compendium ak5e-rules
[00:52:32] Packaging compendium ak5e-talents
```

From there you should be good to go.