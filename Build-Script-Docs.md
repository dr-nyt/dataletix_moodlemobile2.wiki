This documentation describes how to use the custom script to generate a custom build of the moodle app.

**[Notice]** The script has only been tested on Windows 10 OS and might differ slightly depending on the OS.

## Pre-Requisites
Before we access the script, we need to set up the development environment.

You will need to install the following:
* [git](https://git-scm.com/downloads)
* [nvm for Linux/macOS](https://github.com/nvm-sh/nvm#installation-and-update) or [nvm for Windows](https://github.com/coreybutler/nvm-windows/releases)
* [nodeJS](https://nodejs.org/en/download/)
* [Github Desktop](https://desktop.github.com/)
* [Android Studio](https://developer.android.com/studio)
* [Python 3](https://www.python.org/downloads/)

## Build Guide
With Github Desktop open, go to the [repository page](https://github.com/dr-nyt/dataletix_moodlemobile2/tree/master) and clone the repository.

![clone repo](https://user-images.githubusercontent.com/41040912/65157368-ae174200-da41-11e9-8f5d-75ac6080d3b2.png)

***

Open the folder where you cloned the repository and run the file called "script.py". **Make sure to run in Administration**

The script will give you three options to choose from:
* [1] Setup a new build.
* [2] Recompile this build.
* [3] Reset Project to default settings.

**Option [1]** will begin creating a new build using the default repository. Read more on option [1] [below.](https://github.com/dr-nyt/dataletix_moodlemobile2/wiki/Build-Script-Docs/_edit#option-1-setup-a-new-build) (It might not work if you have edited the files, pick option [2] for that.)

**Option [2]** will recompile the project without initializing from the start or editing files. It is recommended to use this option after manually changing around the settings in the files.

**Option [3]** will try to reset the files changed by the files. Please note this only affects the following files:
* config.xml
* src/config.json
* package.json
* google-services.json

***

### Option [1] Setup a new build

When setting up a new build, you will be asked if you want to reset some project files in case they were edited. This is not required but is highly recommended.

***

You will then be asked to fill out the following fields:
* App Name : Name for the app.
* Unique ID : A unique identifier for the app. Eg: com.companyname.appname
* Version : The version number for the app. Eg: 0.0.1
* Version Code: This must be an integer related to the Version. Eg: 1 ✔️ , 001 ❌ , 0.0.1 ❌ , 10 ✔️ 
* App Description: A breif discription about the app
* Theme Color: The general theme color of the app, usually matched with the logo.
* Author Name: Name of the development team or company.
* Author Email: Email of the development team or company.
* Author Website: Website of the development team or company.
* Site URL (optional): You can optionally add the URL for the moodle based website to be directly loaded by the app.
* Privacy Policy (optional): You can add a link to a website hosting the privacy policy for this app if necessary.

***

Then you will be prompted if you want to change the text found in the app that is referencing moodle to be replaced so your app is fully customized. All in-app text can be found in "src\assets\lang\en.json" folder, if you want tweak more text later.

***

Now before the app build commences, you will be asked to replace the placeholder assets/icons with your own assets in the resources/android folder. You may also now freely tweak any other file in the repository. Then type yes on the prompt to let the script continue.

***

The script will take its sweet time to compile for the first time and when it's done, you may find your android project in the platforms/android folder. You can open this project and build it normally, like any other project.

If any errors occur, then feel free to drop an issue [here](https://github.com/dr-nyt/dataletix_moodlemobile2/issues).
