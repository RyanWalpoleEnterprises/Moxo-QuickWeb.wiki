<img src="https://user-images.githubusercontent.com/69621127/220828133-f72e6a87-ef84-495b-83c7-27daf32996ee.png" height=100px/>

## Distributing and Publishing your Moxo Web-App
Now that you've built and compiled your Moxo Web-App for dotLX, you're ready to distribute and publish your app for the public. If you're expecting to distribute to a lot of users, you may instead want to consider creating a .NET project. To learn more, [click here](https://github.com/RyanWalpoleEnterprises/Moxo-QuickWeb/wiki/QuickWeb-.NET).

### Creating a Setup Executable
Now that you've generated your Moxo web-app for dotLX, you're ready to package it and distribute it with a windows installer executable. You may be familiar with this if you've ever installed software on Windows before. They are often referred to as an Installation Wizard. For this step, we are going to run you through using InnoSetup. InnoSetup is a free install script program that allows you to easily create a setup executable using a wizard.

#### Step-by-Step Guide:
1. [Download](https://jrsoftware.org/isdl.php#stable) and open InnoSetup.
2. Click "Create a new script file using the Script Wizard" and click OK

![image](https://user-images.githubusercontent.com/69621127/222329305-d2a978cb-fad8-4bc6-b5d5-ccb42d9c9562.png)

3. Fill out your application information including name, version, publisher and website. These will be visible to the user and will show up in their settings app/control panel.
4. Select a destination folder for your application to install to. We recommend just changing the "Application Folder Name" and naming it after your program unless you're a more advanced user.

![image](https://user-images.githubusercontent.com/69621127/222329510-b3bd530c-803a-4c78-b567-e89599209739.png)

5. When the wizard prompts you for the main executable file, you'll want to click "Browse" and browse to your unzipped web-app directory. You'll want to select the executable named "moxoapp.exe" that you use to open your web app. 
6. You'll then want to click "Add Folder" and add the entire output folder that contains your application. You want to make sure that all the files and folders in your release output folder are included. All files in the directory of your web-app are necessary for it to function, so this step is incredibly important.
7. Continue and follow the prompts until your script is generated. Save your script somewhere, perhaps in the folder along with the rest of your project.
8. Click Run or Build and test your new setup executable. Be sure to test the application as it's installed, and we recommend testing it within a [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-sandbox/windows-sandbox-overview) environment too, just to give you an idea of what the setup process will be like for a new user on a fresh PC.

<h3 id="pub">Publishing your Executable</h3>
Now that you have your setup executable generated, you can publish it so people can download your application. There are a few considerations as to how you'll do this, but most people will host their executable online on their website, GitHub or on a forum.

#### Digital Signing
It may be worth digitally signing your application if you want users to have the easiest experience downloading and installing your program. Applications that are not digitally signed are often seen as untrustworthy by anti-virus programs, modern browsers and operating systems. Users that attempt to install your program may have their browsers and computers warn them that it may be unsafe to install. If you don't want to digitally sign your applications, perhaps make a note of it and give the users instructions on how to continue if their PC or Browser urges them not to continue.

It is important to note, however, if a user is told a program may be unsafe there is a relatively high chance that the user will not continue with the setup. Typical end users do not have a strong reason to disbelieve their computer during such a warning.