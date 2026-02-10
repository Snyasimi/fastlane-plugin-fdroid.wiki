# F-Droid Fastlane Plugin in fedora

F-Droid Fastlane Plugin is a custom fastlane plugin that aims to bring the F_Droid tooling utility to the Fastlane world.

F-Droid is an open-source Android toolkit that enables users to create their own Android App stores and distribute their own apps. It also allows Android developers to create and distribute open source android applications through fdroid.org . Fastlane is an open-source platform aimed at simplifying Android deployments. It automates every aspect of the development and release workflow.

F-droid tooling is made easier as it is embedded with the Fastlane Plugin. Interaction with the tooling is done through DSL which is written in the Fastlane Fastfile. This is way more popular with Android developers.

## Get Started

This tutorial will guide you through your first interactions with the F-Droid Fastlane Plugin. We will install 
- Java 
- Android SDK 
- Fdroidserver 
- Fastlane

 and finally the F-Droid Fastlane Plugin.

## How you'll do it

You will:
 
- Install Java 
- Download and install the Android SDK
- Add the Android SDK to the system path
- Install Fdroidserver 
- Install Ruby 
- Install Fastlane 
- Initialize a Fastlane Project 
- Install the F-Droid Fastlane Plugin.

By the end of this tutorial,you will have a foundational understanding of how the F-Droid Fastlane Plugin is installed and you'll be ready to explore its more advanced use cases.

### What you'll need

* Latest Fedora Version. Mine was fedora server 43 at the time of writing.
* An internet connection

### Install Java

Ensure your system's packages are up to date by running the following command

```
$ sudo dnf update && sudo dnf upgrade

```

Next, we install the Java Development Kit (JDK). It includes the Java Runtime Environment (JRE) needed to run Java programs, as well as the development tools needed to compile and debug code. We do this by running the following command

```
$ sudo dnf search openjdk

```
This command will list all available jdk

To install a jdk run the following command, it will install java 

```
$ sudo dnf install java-25-openjdk.x86_64
```

To verify installation, you can run the following command

```
$ java --version

```

You should get the following output

<img width="714" height="68" alt="image" src="https://github.com/user-attachments/assets/a7d3849e-c50a-43f9-8323-abaf86881f38" />

### Download and Install Android SDK

Create a directory in your home directory to store the download files of the Android SDK: 

```bash
mkdir ~/android-sdk-linux
```

Move into it and download the Android SDK:

```bash
cd ~/android-sdk-linux

wget https://dl.google.com/android/repository/commandlinetools-linux-6858069_latest.zip
```

Verify the integrity of downloaded files:

```bash
$ echo "87f6dcf41d4e642e37ba03cb2e387a542aa0bd73cb689a9e7152aad40a6e7a08  commandlinetools-linux-6858069_latest.zip" | sha256sum -c
  commandlinetools-linux-6858069_latest.zip: OK
```

Unzip the downloaded files:

```bash
sudo apt install unzip

unzip commandlinetools-linux-6858069_latest.zip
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

To install fdroid server in fedora, we will need to use pip and python virtual environment to set up our server tools.
This can be done by:

creating a virtual environment called fdroid in a directory called virtalenv which is under my home directory


```bash
 $ python3 -m venv ~/virtualenv/fdroid
```

after creating the virtual environment, we activate it by running the following command
`source ~/path-to-envfile/bin/activate`

In my case,since the vitrual environment is in my home directory under vitualenv, i will activate my environment by running 

```
$ source ~/virtualenv/fdroid/bin/activate
``` 

### Install Ruby

Install Ruby and build-essential using the following command:

```bash

sudo dnf install ruby ruby-devel gcc gcc-c++ make cmake pkg-config openssl-devel libssh2-devel libgit2-devel libzstd-devel

```

Please note that since ruby 2.7 there might not be a bundle or bundler command. Rather, there might be bundler3.x and bundle3.x . To ensure consistency, alias the bash commands to bundle and bundler respectively. To alias the commands bundler3.3 and bundle3.3 as bundler and bundle respectively, run the command below.

```
$ echo alias bundle=bundle3.3 >> ~/.bashrc && echo alias bundler=bundler3.3 >> ~/.bashrc && source ~/.bashrc
```
You can also check the version running by running the command `bundle --version`. If it more than 3, then you dont need to the above step of aliasing the command.

### Install Fastlane

Create a directory, `fastlane-directory` and move into it:

```bash
mkdir fastlane-directory && cd fastlane-directory
```

Inside the directory, create a Gemfile

```bash
touch Gemfile
```

Add the following content into the Gemfile

```Gemfile
source "https://rubygems.org"

gem "fastlane"
gem "bundler"
```

### Initialize a Fastlane Project

Initialize a Fastlane project and answer the prompts appropriately.

```bash
bundler exec fastlane init
```

The output should be somewhat as shown below

```bash
✔] 🚀
[13:16:24]: Sending anonymous analytics information
[13:16:24]: Learn more at https://docs.fastlane.tools/#metrics
[13:16:24]: No personal or sensitive data is sent.
[13:16:24]: You can disable this by adding `opt_out_usage` at the top of your Fastfile
[✔] Looking for iOS and Android projects in current directory...
[13:16:24]: Created new folder './fastlane'.
[13:16:24]: No iOS or Android projects were found in directory '/root/fastlane-project'
[13:16:24]: Make sure to `cd` into the directory containing your iOS or Android app
[13:16:24]: Alternatively, would you like to manually setup a fastlane config in the current directory instead? (y/n)
y
[13:16:58]: -----------------------------
[13:16:58]: --- Welcome to fastlane 🚀 ---
[13:16:58]: -----------------------------
[13:16:58]: fastlane can help you with all kinds of automation for your mobile app
[13:16:58]: We recommend automating one task first, and then gradually automating more over time
[13:16:58]: ------------------------------------------------------------
[13:16:58]: --- Setting up fastlane so you can manually configure it ---
[13:16:58]: ------------------------------------------------------------
[13:16:58]: It looks like your project isn't set up to do automatic version incrementing
[13:16:58]: To enable fastlane to handle automatic version incrementing for you, please follow this guide:
[13:16:58]: 	https://developer.apple.com/library/content/qa/qa1827/_index.html
[13:16:58]: Afterwards check out the fastlane docs on how to set up automatic build increments
[13:16:58]: 	https://docs.fastlane.tools/getting-started/ios/beta-deployment/#best-practices
[13:16:58]: --------------------------------------------------------
[13:16:58]: --- ✅  Successfully generated fastlane configuration ---
[13:16:58]: --------------------------------------------------------
[13:16:58]: Generated Fastfile at path `./fastlane/Fastfile`
[13:16:58]: Generated Appfile at path `./fastlane/Appfile`
[13:16:58]: Gemfile and Gemfile.lock at path `Gemfile`
[13:16:58]: Please check the newly generated configuration files into git along with your project
[13:16:58]: This way everyone in your team can benefit from your fastlane setup
[13:16:58]: Continue by pressing Enter ⏎

[13:17:00]: fastlane will collect the number of errors for each action to detect integration issues
[13:17:00]: No sensitive/private information will be uploaded, more information: https://docs.fastlane.tools/#metrics
[13:17:00]: ----------------------
[13:17:00]: --- fastlane lanes ---
[13:17:00]: ----------------------
[13:17:00]: fastlane uses a `Fastfile` to store the automation configuration
[13:17:00]: Within that, you'll see different lanes.
[13:17:00]: Each is there to automate a different task, like screenshots, code signing, or pushing new releases
[13:17:00]: Continue by pressing Enter ⏎

[13:17:02]: --------------------------------------
[13:17:02]: --- How to customize your Fastfile ---
[13:17:02]: --------------------------------------
[13:17:02]: Use a text editor of your choice to open the newly created Fastfile and take a look
[13:17:02]: You can now edit the available lanes and actions to customize the setup to fit your needs
[13:17:02]: To get a list of all the available actions, open https://docs.fastlane.tools/actions
[13:17:02]: Continue by pressing Enter ⏎

[13:17:03]: ------------------------------
[13:17:03]: --- Where to go from here? ---
[13:17:03]: ------------------------------
[13:17:03]: 📸  Learn more about how to automatically generate localized App Store screenshots:
[13:17:03]: 		https://docs.fastlane.tools/getting-started/ios/screenshots/
[13:17:03]: 👩‍✈️  Learn more about distribution to beta testing services:
[13:17:03]: 		https://docs.fastlane.tools/getting-started/ios/beta-deployment/
[13:17:03]: 🚀  Learn more about how to automate the App Store release process:
[13:17:03]: 		https://docs.fastlane.tools/getting-started/ios/appstore-deployment/
[13:17:03]: 👩‍⚕️  Learn more about how to setup code signing with fastlane
[13:17:03]: 		https://docs.fastlane.tools/codesigning/getting-started/
[13:17:03]:
[13:17:03]: To try your new fastlane setup, just enter and run
[13:17:03]: $ fastlane custom_lane
```
### Install F-Droid Fastlane Plugin into the initialized Fastlane Project

Let's now add the F-Droid Fastlane Plugin into our Fastlane project.

The F-Droid Fastlane plugin is available on Github at `https://github.com/PaulMayero/fastlane-plugin-fdroid` . To have it installed in the initialized Fastlane project, execute the command below

```shell
$ bundle exec fastlane add_plugin fdroid

[✔] 🚀
[13:56:55]: Seems like the plugin is not available on RubyGems, what do you want to do?
1. Git URL
2. Local Path
3. RubyGems.org ('fastlane-plugin-fdroid' seems to not be available there)
4. Other Gem Server
?  1
[13:57:07]: Please enter the URL to the plugin, including the protocol (e.g. https:// or git://)
https://github.com/PaulMayero/fastlane-plugin-fdroid
[13:57:13]: Plugin 'fastlane-plugin-fdroid' was added to './fastlane/Pluginfile'
[13:57:13]: Make sure to commit your Gemfile, Gemfile.lock and Pluginfile to version control
Installing plugin dependencies...
sh: 1: bundle: not found
$ bundle exec fastlane fdroid
$ [✔] 🚀
+--------------------------------------------------------------------------+
|                               Used plugins                               |
+------------------------+---------+---------------------------------------+
| Plugin                 | Version | Action                                |
+------------------------+---------+---------------------------------------+
| fastlane-plugin-fdroid | 0.3.0   | fdroid_request_app_for_packaging,     |
|                        |         | fdroid_submit_repo_to_dapper_registry |
+------------------------+---------+---------------------------------------+

[14:01:40]: ------------------------------
[14:01:40]: --- Step: default_platform ---
[14:01:40]: ------------------------------
+------------------------+
|      Lane Context      |
+------------------+-----+
| DEFAULT_PLATFORM | ios |
+------------------+-----+
[14:01:40]: Could not find lane 'ios fdroid'. Available lanes: ios custom_lane

+---------------------------------------+
|           fastlane summary            |
+------+------------------+-------------+
| Step | Action           | Time (in s) |
+------+------------------+-------------+
| 1    | default_platform | 0           |
+------+------------------+-------------+

[14:01:40]: fastlane finished with errors

[!] Could not find lane 'ios fdroid'. Available lanes: ios custom_lane
```
You have successfully installed the F-Droid Fastlane plugin. Congratulations!