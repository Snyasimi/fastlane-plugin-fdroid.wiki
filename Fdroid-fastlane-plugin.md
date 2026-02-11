Welcome to the fastlane-plugin-fdroid wiki!

# F-Droid Fastlane Plugin

F-Droid Fastlane Plugin is a custom fastlane plugin that imas to bring the F_Droid tooling utility to the Fastlane world.
F-Droid is an open-source Android toolkit that enables users to create their own Android App stores and distribute their own apps. It also allows Android developers to create and distribute open source android applications through fdroid.org . Fastlane is an open-source platform aimed at simplifying Android deployments. It automates every aspect of the development and release workflow.
F-droid tooling is made easier as it is embedded with the Fastlane Plugin. Interaction with the tooling is done through DSL which is written in the Fastlane Fastfile. This is way more popular with Android developers.

## Get Started

This tutorial will guide you through your first interactions with the F-Droid Fastlane Plugin. We will install Java, Android SDK, Fdroidserver, Fastlane and finally the F-Droid Fastlane Plugin.

## How you'll do it

You will install Java, download and install the  Android SDK, add the Android SDK to the system path, install Fdroidserver, install Ruby, install Fastlane, initialize a Fastlane Project, install the F-Droid Fastlane Plugin.
By the end of this tutorial,you will have a foundational understanding of how the F-Droid Fastlane Plugin is installed and you'll be ready to explore its more advanced use cases.
What you'll need


Latest Debian Version. Debian Trixie as of the time of writing.
An internet connection

### Install Java

Ensure your system's packages are up to date.

```bash
sudo apt update
```

Install the Java Development Kit (JDK). It includes the Java Runtime Environment (JRE) needed to run Java programs, as well as the development tools needed to compile and debug code.

```bash
sudo apt install default-jdk
```

Once installation is complete, verify success by checking the java version:

```bash
java --version
openjdk 21.0.10 2026-01-20

```
### Download and Install Android SDK

Create a directory to store the download files of the Android SDK:

```bash
mkdir ~/android-sdk-linux
```

Move into it and download the Android SDK:

```bash
cd ~/android-sdk-linux

wget https://dl.google.com/android/repository/commandlinetools-linux-6858069_latest.zip
```

Verify the downloaded files:

```bash
$ echo "87f6dcf41d4e642e37ba03cb2e387a542aa0bd73cb689a9e7152aad40a6e7a08  commandlinetools-linux-6858069_latest.zip" | sha256sum -c
  commandlinetools-linux-6858069_latest.zip: OK
```

Add the Android SDK to the path as ANDROID_HOME:

```bash
export ANDROID_HOME="$HOME/android-sdk-linux"
```

Install the Android SDK and say yes, when prompted:

```bash
./cmdline-tools/bin/sdkmanager --sdk_root="$ANDROID_HOME" platform-tools "build-tools;30.0.3"
```

Add ANDROID_HOME permanently to the shell:

```bash
echo export ANDROID_HOME=$ANDROID_HOME >> ~/.bashrc
```

### Install fdroidserver

Install fdroidserver:

```bash
sudo apt install fdroidserver
```

#### Verify installation

```
fdroid --version
2.4.2
```

### Install Ruby

Install Ruby and build-essential:

```bash
sudo apt install ruby-full build-essential cmake pkg-config libssl-dev libssh2-1-dev libgit2-dev libzstd-dev
```

#### Verify installation

```
ruby --version
ruby 3.3.8 (2025-04-09 revision b200bad6cd) [x86_64-linux-gnu]
```

Please note that since ruby 2.7 there might not be a bundle or bundler command. Rather, there might be bundler3.x and bundle3.x . To ensure consistency, alias the bash commands to bundle and bundler respectively. To alias the commands bundler3.3 and bundle3.3 as bundler and bundle respectively, run the command below.

```bash
echo alias bundle=bundle3.3 >> ~/.bashrc && echo alias bundler=bundler3.3 >> ~/.bashrc && source ~/.bashrc
```

### Install Fastlane

Create a directory, `fastlane-directory` and move into it:

```bash
mkdir fastlane-directory && cd fastlane-directory
```

Inside the directory, create a Gemfile

```shell
touch Gemfile
```
Add the following contents into the Gemfile
```
source "https://rubygems.org"

gem "fastlane"
gem "bundler"

```
To install fast lane, run
```
 bundler install
```
Verify fastlane installation 
```
$ bundler exec fastlane --version

fastlane installation at path:
/var/lib/gems/3.3.0/gems/fastlane-2.229.1/bin/fastlane
-----------------------------
[✔] 🚀
fastlane 2.229.1
```

### Initialize a Fastlane Project

Initialize a Fastlane project and answer the prompts appropriately.

```bash
bundler exec fastlane init
```

The output should be somewhat as shown below

```
✔] 🚀                                                                                                                                                
[03:03:12]: Sending anonymous analytics information                                                                                                   
[03:03:12]: Learn more at https://docs.fastlane.tools/#metrics                                                                                        
[03:03:12]: No personal or sensitive data is sent.                                                                                                    
[03:03:12]: You can disable this by adding `opt_out_usage` at the top of your Fastfile                                                                
[✔] Looking for iOS and Android projects in current directory...                                                                                      
[03:03:12]: Created new folder './fastlane'.                                                                                                          
[03:03:12]: No iOS or Android projects were found in directory '/home/azureuser/fastlane_project/fastlane-directory'                                  
[03:03:12]: Make sure to `cd` into the directory containing your iOS or Android app                                                                   
[03:03:12]: Alternatively, would you like to manually setup a fastlane config in the current directory instead? (y/n)
y
[03:09:39]: -----------------------------
[03:09:39]: --- Welcome to fastlane 🚀 ---
[03:09:39]: -----------------------------
[03:09:39]: fastlane can help you with all kinds of automation for your mobile app
[03:09:39]: We recommend automating one task first, and then gradually automating more over time
[03:09:39]: ------------------------------------------------------------
[03:09:39]: --- Setting up fastlane so you can manually configure it ---
[03:09:39]: ------------------------------------------------------------
[03:09:39]: It looks like your project isn't set up to do automatic version incrementing
[03:09:39]: To enable fastlane to handle automatic version incrementing for you, please follow this guide:
[03:09:39]:     https://developer.apple.com/library/content/qa/qa1827/_index.html
[03:09:39]: Afterwards check out the fastlane docs on how to set up automatic build increments
[03:09:39]:     https://docs.fastlane.tools/getting-started/ios/beta-deployment/#best-practices
[03:09:39]: --------------------------------------------------------
[03:09:39]: --- ✅  Successfully generated fastlane configuration ---
[03:09:39]: --------------------------------------------------------
[03:09:39]: Generated Fastfile at path `./fastlane/Fastfile`
[03:09:39]: Generated Appfile at path `./fastlane/Appfile`
[03:09:39]: Gemfile and Gemfile.lock at path `Gemfile`
[03:09:39]: Please check the newly generated configuration files into git along with your project
[03:09:39]: This way everyone in your team can benefit from your fastlane setup
[03:09:39]: Continue by pressing Enter ⏎

[03:10:31]: fastlane will collect the number of errors for each action to detect integration issues
[03:10:31]: No sensitive/private information will be uploaded, more information: https://docs.fastlane.tools/#metrics
[03:10:31]: ----------------------
[03:10:31]: --- fastlane lanes ---
[03:10:31]: ----------------------
[03:10:31]: fastlane uses a `Fastfile` to store the automation configuration
[03:10:31]: Within that, you'll see different lanes.
[03:10:31]: Each is there to automate a different task, like screenshots, code signing, or pushing new releases
[03:10:31]: Continue by pressing Enter ⏎

[03:10:46]: --------------------------------------
[03:10:46]: --- How to customize your Fastfile ---
[03:10:46]: --------------------------------------
[03:10:46]: Use a text editor of your choice to open the newly created Fastfile and take a look
[03:10:46]: You can now edit the available lanes and actions to customize the setup to fit your needs
[03:10:46]: To get a list of all the available actions, open https://docs.fastlane.tools/actions
[03:10:46]: Continue by pressing Enter ⏎

[03:10:58]: ------------------------------
[03:10:58]: --- Where to go from here? ---
[03:10:58]: ------------------------------
[03:10:58]: 📸  Learn more about how to automatically generate localized App Store screenshots:
[03:10:58]:             https://docs.fastlane.tools/getting-started/ios/screenshots/
[03:10:58]: 👩‍✈️  Learn more about distribution to beta testing services:
[03:10:58]:             https://docs.fastlane.tools/getting-started/ios/beta-deployment/
[03:10:58]: 🚀  Learn more about how to automate the App Store release process:
[03:10:58]:             https://docs.fastlane.tools/getting-started/ios/appstore-deployment/
[03:10:58]: 👩‍⚕️  Learn more about how to setup code signing with fastlane
[03:10:58]:             https://docs.fastlane.tools/codesigning/getting-started/
[03:10:58]: 
[03:10:58]: To try your new fastlane setup, just enter and run
[03:10:58]: $ fastlane custom_lane
```

### Install F-Droid Fastlane Plugin into the initialized Fastlane Project

Let's now add the F-Droid Fastlane Plugin into our Fastlane project.

The F-Droid Fastlane plugin is available on Github at https://github.com/PaulMayero/fastlane-plugin-fdroid . To have it installed in the initialized Fastlane project, execute the command below.
```shell
$ bundle exec fastlane add_plugin fdroid

[✔] 🚀                                                                                                                                                
[03:14:07]: Seems like the plugin is not available on RubyGems, what do you want to do?                                                               
1. Git URL                                                                                                                                            
2. Local Path                                                                                                                                         
3. RubyGems.org ('fastlane-plugin-fdroid' seems to not be available there)                                                                            
4. Other Gem Server                                                                                                                                   
?  1                                                                                                                                                  
[03:15:33]: Please enter the URL to the plugin, including the protocol (e.g. https:// or git://)                                                      
https://github.com/PaulMayero/fastlane-plugin-fdroid                                                                                                  
[03:15:45]: Plugin 'fastlane-plugin-fdroid' was added to './fastlane/Pluginfile'                                                                      
[03:15:45]: It looks like fastlane plugins are not yet set up for this project.                                                                       
[03:15:45]: fastlane will modify your existing Gemfile at path '/home/user/fastlane_project/fastlane-directory/Gemfile'                          
[03:15:45]: This change is necessary for fastlane plugins to work                                                                                     
[03:15:45]: Should fastlane modify the Gemfile at path '/home/user/fastlane_project/fastlane-directory/Gemfile' for you? (y/n)                   
y                                                                                                                                                     
[03:15:57]: Successfully modified '/home/user/fastlane_project/fastlane-directory/Gemfile'                                                       
[03:15:57]: Make sure to commit your Gemfile, Gemfile.lock and Pluginfile to version control                                                          
Installing plugin dependencies...                                                                                                                     
sh: 1: bundle: not found  
```

With the error above, you can solve it be running the command `bundle install` and the fdroid fastlane plugin will be succesfully installed. To verify its installation, run the command

```
$ bundle exec fastlane fdroid
[✔] 🚀 
+---------------------------------------------------------------------------+
|                               Used plugins                                |
+------------------------+---------+----------------------------------------+
| Plugin                 | Version | Action                                 |
+------------------------+---------+----------------------------------------+
| fastlane-plugin-fdroid | 1.0.0   | fdroid_request_app_for_packaging,      |
|                        |         | fdroid_set_up_nightly_repo_on_github,  |
|                        |         | fdroid_set_up_nightly_repo_on_gitlab,  |
|                        |         | fdroid_submit_repo_to_dapper_registry  |
+------------------------+---------+----------------------------------------+

[03:25:33]: ------------------------------
[03:25:33]: --- Step: default_platform ---
[03:25:33]: ------------------------------
+------------------------+
|      Lane Context      |
+------------------+-----+
| DEFAULT_PLATFORM | ios |
+------------------+-----+
[03:25:33]: Could not find lane 'ios fdroid'. Available lanes: ios custom_lane

+---------------------------------------+
|           fastlane summary            |
+------+------------------+-------------+
| Step | Action           | Time (in s) |
+------+------------------+-------------+
| 1    | default_platform | 0           |
+------+------------------+-------------+

[03:25:33]: fastlane finished with errors

[!] Could not find lane 'ios fdroid'. Available lanes: ios custom_lane
```

You have successfully installed the F-Droid Fastlane plugin. Congratulations!

## Next Steps

You have installed Fastlane, Fdroidserver and the F-Droid Fastlane Plugin. Curious to see what else you can do with F-Droid Fastlane Plugin?

See our how-to guides, packed with instructions to help you achieve specific goals with the F-Droid Fastlane Plugin.

## How-to Guides

### How-to Request an App to be packaged on fdroid.org

This tutorial will show you how to request an Android application to be packaged for fdroid.org . We will use the already installed F-Droid Fastlane plugin.

#### Create a user account on gitlab.com

You will head over to https://gitlab.com/users/sign_up and create a user account. Once, you are done, head over to https://gitlab.com/users/sign_in log into your user account. This is necessary since fdroid.org is hosted onto Gitlab at https://gitlab.com/fdroid .

#### Create a Gitlab personal token

Once logged in, head over to https://gitlab.com/-/user_settings/personal_access_tokens?page=1&state=active&sort=expires_asc to create a Personal Access token with scope access to the API. You will see a page as below
<img width="1354" height="574" alt="image" src="https://github.com/user-attachments/assets/dc4c8cf2-bccd-433e-a302-8c2126042482" />

Click on the "Add new token" button. You will now be at the page as below.
<img width="1354" height="574" alt="image" src="https://github.com/user-attachments/assets/6c030a89-492c-423e-a3cf-18762e0ef53a" />

Create a token called "fdroid-RFP-token". Its description will be "token used to create a Request for packaging issue on f-droid.org". Its scope will be 
- "api Grants complete read/write access to the API, including all groups and projects, the container registry, the dependency proxy, and the package registry."
 Select the date you'd want the token to expire. By default Gitlab puts the expiry date a year from the the date of creation.



It will be somewhat as below.

<img width="1353" height="579" alt="image" src="https://github.com/user-attachments/assets/14deb628-1378-45a4-b896-c4afb04fba21" />

Click on the "Create Token" .
<img width="1353" height="579" alt="image" src="https://github.com/user-attachments/assets/555bd7c8-e4f1-49c3-997e-c0985865d28c" />

Once successful, you will see the page below.

<img width="1353" height="579" alt="image" src="https://github.com/user-attachments/assets/b5aaf696-b40d-4672-bb05-f214da2e56ac" />

Copy the token value and put it in a safe place. It will be used later in the guide.

#### Add the request for packaging lane onto the Fastlane Fastfile

In the fastlane-directory we had created in the `Getting started` tutorial, open the `FastFile`.

`cd /root/fastlane-directory && nano fastlane/Fastfile`

The file should contain the following contents

```

# This file contains the fastlane.tools configuration
# You can find the documentation at https://docs.fastlane.tools
#
# For a list of all available actions, check out
#
#     https://docs.fastlane.tools/actions
#
# For a list of all available plugins, check out
#
#     https://docs.fastlane.tools/plugins/available-plugins
#

# Uncomment the line if you want fastlane to automatically update itself
# update_fastlane

default_platform(:ios)

platform :ios do
  desc "Description of what the lane does"
  lane :custom_lane do
    # add actions here: https://docs.fastlane.tools/actions
  end
end


```

Add a custom lane in the `fastlane/Fastfile` with the content below.

```Fastfile
desc "Open issue to have app packaged on F-Droid"
  lane :request_app_on_fdroid do
    fdroid_request_app_for_packaging
  end
```

The final `fastlane/Fastfile` will be as below. 

```

# This file contains the fastlane.tools configuration
# You can find the documentation at https://docs.fastlane.tools
#
# For a list of all available actions, check out
#
#     https://docs.fastlane.tools/actions
#
# For a list of all available plugins, check out
#
#     https://docs.fastlane.tools/plugins/available-plugins
#

# Uncomment the line if you want fastlane to automatically update itself
# update_fastlane

default_platform(:ios)

platform :ios do
  desc "Description of what the lane does"
  lane :custom_lane do
    # add actions here: https://docs.fastlane.tools/actions
  end


  desc "Open issue to have app packaged on Fdroid"
        lane :request_app_on_fdroid do 
                 fdroid_request_app_for_packaging
  end
 
end

```

Save and close the `fastlane/Fastfile`.


#### Create a .env file to store the gitlab personal token

Create a `.env` file and open it.

```bash
touch .env && nano .env
```

Paste the content below into the `.env` file. Replace `#paste-of-gitlab-token-you-had-copied earlier` with the actual token you had copied earlier. Save and close the file.

```bash
GITLAB_PRIVATE_TOKEN: #paste-of-gitlab-token-you-had-copied earlier
```

#### Request your app to be packaged on fdroid.org

Request your app to be packaged on fdroid.org by running the command below

```bash
bundle exec fastlane request_app_on_fdroid
```

You will see a couple of prompts. Answer them with the details of the App you want packaged. Below is an example of how you can go about it using the details of the F-Droid client.

```shell
$ bundle exec fastlane request_app_on_fdroid

✔] 🚀
+--------------------------------------------------------------------------+
|                               Used plugins                               |
+------------------------+---------+---------------------------------------+
| Plugin                 | Version | Action                                |
+------------------------+---------+---------------------------------------+
| fastlane-plugin-fdroid | 0.3.0   | fdroid_request_app_for_packaging,     |
|                        |         | fdroid_submit_repo_to_dapper_registry |
+------------------------+---------+---------------------------------------+

[15:35:48]: ------------------------------
[15:35:48]: --- Step: default_platform ---
[15:35:48]: ------------------------------
[15:35:48]: Driving the lane 'ios request_app_on_fdroid' 🚀
[15:35:48]: ----------------------------------------------
[15:35:48]: --- Step: fdroid_request_app_for_packaging ---
[15:35:48]: ----------------------------------------------
[15:35:48]: Enter package name of app: org.fdroid.fdroid
[15:35:58]: Enter link to the source code: https://gitlab.com/fdroid/fdroidclient
[15:36:14]: Enter link of app on any other App store:
[15:36:25]: Add license of app: GNU General Public license
[15:36:57]: What category does this app belong to: App store client
[15:37:13]: Summary of the app: This is the F-Droid Client that is used to download apps from F-Droid compartible repositories
[15:37:58]: Long description of the app: Client for F-Droid, the Free Software repository system for Android.
[15:38:24]: RFP issue created: org.fdroid.fdroid (https://gitlab.com/fdroid/rfp/-/issues/3417)

+-------------------------------------------------------+
|                   fastlane summary                    |
+------+----------------------------------+-------------+
| Step | Action                           | Time (in s) |
+------+----------------------------------+-------------+
| 1    | default_platform                 | 0           |
| 2    | fdroid_request_app_for_packaging | 156         |
+------+----------------------------------+-------------+

[15:38:24]: fastlane.tools finished successfully 🎉
```

You can now head over to the link provided at RFP issue created and see the state of the Request. Check out the link https://gitlab.com/fdroid/rfp/-/issues/3417 for an example of what you you can expect.

Congratulations for opening your first request for packaging on fdroid.org!

### How-to Create an F-Droid Repository, update it and deploy it using Fastlane

This tutorial aims to show how a F-Droid repository can be created using Fastlane. It uses the underlying fdroidserver tooling being called from Fastlane.

#### Creating a F-Droid Repository using Fastlane

To create a F-Droid repo using fastlane, fdroidserver and fastlane should have been installed succesfully.

In the previously created directory,`fastlane-directoy/`, open the `fastlane/Fastfile` file.You can now head over to the link provided at RFP issue created and see the state of the Request. Check out the link [rfp#3417 (closed)](https://gitlab.com/fdroid/rfp/-/issues/3417) for an example of what you you can expect.
Congratulations for opening your first request for packaging on fdroid.org!
How-to Create an F-Droid Repository, update it and deploy it using Fastlane

This tutorial aims to show how a F-Droid repository can be created using Fastlane. It uses the underlying fdroidserver tooling being called from Fastlane.
Creating a F-Droid Repository using Fastlane

To create a F-Droid repo using fastlane, fdroidserver and fastlane should have been installed succesfully.
In the previously created directory,fastlane-directoy/, open the fastlane/Fastfile file.

`nano fastlane/Fastfile`

Add the following content in the `fastlane/Fastfile` file.

```shell
desc "create F-Droid repo"
  lane :create_repo do
    sh("fdroid init")
  end
```
The updated version of `fastlane/Fastfile` will be as below.

```
# This file contains the fastlane.tools configuration`
# You can find the documentation at https://docs.fastlane.tools
#
# For a list of all available actions, check out
#
#     https://docs.fastlane.tools/actions
#
# For a list of all available plugins, check out
#
#     https://docs.fastlane.tools/plugins/available-plugins
#

# Uncomment the line if you want fastlane to automatically update itself
# update_fastlane

default_platform(:ios)

platform :ios do
  desc "Description of what the lane does"
  lane :custom_lane do
    # add actions here: https://docs.fastlane.tools/actions
  end


  desc "Open issue to have app packaged on Fdroid"
        lane :request_app_on_fdroid do 
                 fdroid_request_app_for_packaging
        end

  desc "Create Fdroid repo"
        lane :create_repo do
                sh("fdroid init")
        end

 
end
```

To create the f-droid repo, run the command below

`bundle exec fastlane create_repo`


Please note that the repository is created in the `fastlane-directory/fastlane` path. Contents of the path can be seen by running the command below:


The output will be as below

```
[✔] 🚀                                                                                                                                                
+---------------------------------------------------------------------------+                                                                         
|                               Used plugins                                |                                                                         
+------------------------+---------+----------------------------------------+  
| Plugin                 | Version | Action                                 |
+------------------------+---------+----------------------------------------+
| fastlane-plugin-fdroid | 1.0.0   | fdroid_request_app_for_packaging,      |
|                        |         | fdroid_set_up_nightly_repo_on_github,  |
|                        |         | fdroid_set_up_nightly_repo_on_gitlab,  |
|                        |         | fdroid_submit_repo_to_dapper_registry  |
+------------------------+---------+----------------------------------------+

[07:03:03]: ------------------------------
[07:03:03]: --- Step: default_platform ---
[07:03:03]: ------------------------------
[07:03:03]: Driving the lane 'ios create_repo' 🚀
[07:03:03]: -------------------------
[07:03:03]: --- Step: fdroid init ---
[07:03:03]: -------------------------
[07:03:03]: $ fdroid init
[07:03:21]: ▸ Built repo based in "/home/azureuser/fastlane_project/fastlane-directory/fastlane" with this config:
[07:03:21]: ▸ Android SDK:                      /home/azureuser/android-sdk-linux
[07:03:21]: ▸ Keystore for signing key: keystore.p12
[07:03:21]: ▸ To complete the setup, add your APKs to "/home/azureuser/fastlane_project/fastlane-directory/fastlane/repo"
[07:03:21]: ▸ then run "fdroid update -c; fdroid update".  You might also want to edit
[07:03:21]: ▸ "config.yml" to set the URL, repo name, and more.  You should also set up
[07:03:21]: ▸ a signing key (a temporary one might have been automatically generated).
[07:03:21]: ▸ For more info: https://f-droid.org/docs/Setup_an_F-Droid_App_Repo
[07:03:21]: ▸ and https://f-droid.org/docs/Signing_Process

+---------------------------------------+
|           fastlane summary            |
+------+------------------+-------------+
| Step | Action           | Time (in s) |
+------+------------------+-------------+
| 1    | default_platform | 0           |
| 2    | fdroid init      | 18          |
+------+------------------+-------------+

[07:03:21]: fastlane.tools finished successfully 🎉
```

To confirm the fdroid repo has been created, you can list the contents of the `fastlane-directory/fastlane`

`ls fastlane/`

The output shows that a F-Droid Repo has been created successfully. This can be seen below.

```shell
$ ls fastlane/
Appfile  Fastfile  Pluginfile  README.md  config.yml  keystore.p12  repo  report.xml
```

Congratulations on successfully creating a F-Droid repo using Fastlane.

#### Adding apks into the Repo

You can now add apks into the created repository to distribute them. The apks files will be downloaded from the fdroid.org website and into the `repo` directory. This is done when the command below is run.

`cd fastlane/repo && wget https://f-droid.org/repo/app.flicky_720.apk`

The command does this

- moves into the  `fastlane/repo` directory.
- downloads an apk from `https://f-droid.org/repo/app.flicky_720.apk`.

#### Updating the Repo

Once the apks file is downloaded into the `repo` directory. The Repository has to be updated. Add a new lane in the `Fastfile` with the following content.

```
desc "update fdroid repo"
  lane :update_repo do
    sh("fdroid update && fdroid update -c")
  end
```

The updated `Fastfile` will now be as below:

```
# This file contains the fastlane.tools configuration
# You can find the documentation at https://docs.fastlane.tools
#
# For a list of all available actions, check out
#
#     https://docs.fastlane.tools/actions
#
# For a list of all available plugins, check out
#
#     https://docs.fastlane.tools/plugins/available-plugins
#

# Uncomment the line if you want fastlane to automatically update itself
# update_fastlane

default_platform(:ios)

platform :ios do
  desc "Description of what the lane does"
  lane :custom_lane do
    # add actions here: https://docs.fastlane.tools/actions
  end


  desc "Open issue to have app packaged on Fdroid"
        lane :request_app_on_fdroid do 
                 fdroid_request_app_for_packaging
        end

  desc "Create Fdroid repo"
        lane :create_repo do
                sh("fdroid init")
        end
  desc "update fdroid repo"
        lane :update_repo do
                sh("fdroid update && fdroid update -c")
        end

 
end

```

To update the repo, move back to the `fastlane-directory/` directory and run the command below:

```bash
bundle exec fastlane update_repo
```

The output should be as below.

```
[✔] 🚀                                                                                                                                                
+---------------------------------------------------------------------------+                                                                         
|                               Used plugins                                |                                                                         
+------------------------+---------+----------------------------------------+                                                                         
| Plugin                 | Version | Action                                 |                                                                         
+------------------------+---------+----------------------------------------+                                                                         
| fastlane-plugin-fdroid | 1.0.0   | fdroid_request_app_for_packaging,      |
|                        |         | fdroid_set_up_nightly_repo_on_github,  |
|                        |         | fdroid_set_up_nightly_repo_on_gitlab,  |
|                        |         | fdroid_submit_repo_to_dapper_registry  |
+------------------------+---------+----------------------------------------+

[07:19:03]: ------------------------------
[07:19:03]: --- Step: default_platform ---
[07:19:03]: ------------------------------
[07:19:03]: Driving the lane 'ios update_repo' 🚀
[07:19:03]: -----------------------------------------------
[07:19:03]: --- Step: fdroid update && fdroid update -c ---
[07:19:03]: -----------------------------------------------
[07:19:03]: $ fdroid update && fdroid update -c
[07:19:03]: ▸ 2026-02-10 07:19:03,663 WARNING: repo_icon "repo/icons/icon.png" does not exist! Check "config.yml".
[07:19:05]: ▸ 2026-02-10 07:19:05,283 INFO: Creating signed index with this key (SHA256):
[07:19:05]: ▸ 2026-02-10 07:19:05,284 INFO: FC 10 60 03 BB D9 7F 5E 82 67 DC 15 EE 01 CE 05 AF C8 A1 9B 63 38 E1 AE FF B0 9E 9F 67 A8 B5 9F
[07:19:07]: ▸ 2026-02-10 07:19:07,901 WARNING: repo_icon "repo/icons/icon.png" does not exist, generating placeholder.
[07:19:13]: ▸ 2026-02-10 07:19:13,690 INFO: Finished
[07:19:14]: ▸ 2026-02-10 07:19:14,234 WARNING: repo_icon "repo/icons/icon.png" does not exist! Check "config.yml".
[07:19:15]: ▸ 2026-02-10 07:19:15,855 INFO: Creating signed index with this key (SHA256):
[07:19:15]: ▸ 2026-02-10 07:19:15,855 INFO: FC 10 60 03 BB D9 7F 5E 82 67 DC 15 EE 01 CE 05 AF C8 A1 9B 63 38 E1 AE FF B0 9E 9F 67 A8 B5 9F
[07:19:18]: ▸ 2026-02-10 07:19:18,368 WARNING: repo_icon "repo/icons/icon.png" does not exist, generating placeholder.
[07:19:24]: ▸ 2026-02-10 07:19:24,263 INFO: Finished

+--------------------------------------------------------+
|                    fastlane summary                    |
+------+-----------------------------------+-------------+
| Step | Action                            | Time (in s) |
+------+-----------------------------------+-------------+
| 1    | default_platform                  | 0           |
| 2    | fdroid update && fdroid update -c | 21          |
+------+-----------------------------------+-------------+

[07:19:24]: fastlane.tools finished successfully 🎉
```

#### Deploying the Repo using nginx

With the Repo created, it is only necessary to deploy it so that other users can access the apks in it. 
 For the deployment, we will be using nginx to host our repository.

For that, make sure nginx is installed, we will verify using this command
 
```bash
nginx -v
nginx version: nginx/1.18.0
```
if it is not installed, you can install nginx using the apt package manager using the following command 

```
apt install nginx

```

Once we have verified the installation, we need to configure nginx to host our repository and make it available on the internet.
To do this, we will create a new directory under `/var/www/` and name it fdroid.
This will be the directory containing our fdroid repository.

your `/var/www/` should contain the `fdroid` directory

After creating the directory, we go to where our fdroid repository is then open the `config.yaml` to add rsync and SCP configuration options.
 

