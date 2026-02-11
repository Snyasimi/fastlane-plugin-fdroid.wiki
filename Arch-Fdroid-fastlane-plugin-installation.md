# F-Droid Fastlane Plugin in Arch Linux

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

How you'll do it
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

What you'll need
Latest Arch linux installation. Mine was 
```
Operating System: Arch Linux                       
Kernel: Linux 6.6.9-arch1-1
```
- An internet connection

Before we begin installation, we need to update our system
We do this by running the following command,The following command synchronizes the repository databases and updates the system's packages
```
$ sudo pacman -Syu
```
After running the update, we can install java

### Installing Java

To install java development kit, we run the following command

```
$pacman -Sy jdk25-openjdk
```

To confirm the installation was successful, you can run the following command 

```bash
$ java --version
```

The command should display the jdk version running in you machine, it should show the following output

```
openjdk 25.0.2 2026-01-20
OpenJDK Runtime Environment (build 25.0.2)
OpenJDK 64-Bit Server VM (build 25.0.2, mixed mode, sharing)
```
Once we have confirmed our installation, next is to download the android SDK

### Downloading and Installing Android SDK

To install the android SDK we first create a directory to store the download files of the Android SDK:
we do this by running the following command
```
$ mkdir ~/android-sdk-linux
```
This command should create a directory named `android-sdk-linux` under your home directory. It is important that the android sdk be licated in the home directory as fdroid and fastlane default to this path for the android SDK.

we then move into the `android-sdk-linux` directory;

Once in the directory, we download the android SDK using the `wget` , we run the following command to download the files
```
$ wget https://dl.google.com/android/repository/commandlinetools-linux-6858069_latest.zip
```
Once the download is done, we verify the integrity of the file by running the following command

```
 $echo "87f6dcf41d4e642e37ba03cb2e387a542aa0bd73cb689a9e7152aad40a6e7a08  commandlinetools-linux-6858069_latest.zip" | sha256sum -c

commandlinetools-linux-6858069_latest.zip: OK #this should be the output  
```
Once verification is done, we need to unzip the file as it is downloaded as a zipfile.
To unzip it, we first confirm we have a program to unzip by running

```
$ unzip -v
```

if it returns an error saying the command doesn't exist, we need to install it by running 

```
$ sudo pacman -Sy unzip
```

Once it is installed, we extract the downloaded file contents,  we do this by running the following command 

```
$ unzip commandlinetools-linux-6858069_latest.zip
```

#### Adding ANDROID_HOME to PATH 

To add the android sdk to  path, we run the following command

```
$ `export ANDROID_HOME="$HOME/android-sdk-linux"
```
This is important as we will need the variable to be stored permanently so that any script making use of the variable doesn't fail

#### Add ANDROID_HOME permanently to the shell:

TO add the path permanently we run the following command, please not, that since im using bash, the contents will be echoed in the `.bashrc`, if youre using zsh, you can modify the command to have `!/.zhrc` or any your preferred shell config file.

```bash
echo export ANDROID_HOME=$ANDROID_HOME >> ~/.bashrc
```

Once the files are extracted, from our earlier step; we install the Android SDK and say yes, when prompted for an agreement;
to install the sdk, we run the following command;

```
$ ./cmdline-tools/bin/sdkmanager --sdk_root="$ANDROID_HOME" platform-tools "build-tools;30.0.3"
```

If you are getting an error that says 
```
ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.
```
 This indicates that we will have to add JAVA_HOME to path and add it as an Enviromental variable, If you're not getting any error, feel free to skip this section

We will have to Create the JAVA_HOME enviromental variable and make it accessible, we do this by;

1. Check where java is currently installed, this can be done by running the following command

```
$ readlink -f $(which java)

/usr/lib/jvm/java-25-openjdk/bin/java #output of the java binary
```

copy the path provided and edit your ` ~/.bashrc ` file to add the `JAVA_HOME` variable and add it to path.
To do this open the ` ~/.bashrc ` file with your desired text editor and add the following 

```
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk/
export PATH="$JAVA_HOME/bin:$PATH"
```
These lines should add the variable and add it to `PATH`
Once done, save the file and exit.

We now need to refresh our `~/.bashrc` by running the command 

```
$ source ~/.bashrc
```
Once done, we can now retry our command:

```
$ ./cmdline-tools/bin/sdkmanager --sdk_root="$ANDROID_HOME" platform-tools "build-tools;30.0.3"
```
Once installation is done, we can now install the fdroid server

### Installing fdroidserver-tools

To install fdroid server in arch, we will need the following installed
- python3 
- python virtual environment
- pip 
- git

These will be needed to set up our server tools.

If you dont have them installed, you can go through this walk through to install
 
- pip  [installation guide](https://linuxvox.com/blog/install-pip-arch-linux/)
- python3 [ arch installation guide ](https://linuxcapable.com/how-to-install-python-on-arch-linux/)

To create a virtual environment called fdroid in a directory called virtalenv which is under my home directory, we run the following command
```
 $ python3 -m venv ~/virtualenv/fdroid
```
after creating the virtual environment, we activate it by running the following command
 
```
$source ~/path-to-envfile/bin/activate
```
In my case,since the vitrual environment is in my home directory under vitualenv, i will activate my environment by running

```
$ source ~/virtualenv/fdroid/bin/activate
```

To install the fdroidserver tools, we run the following command 

```
pip install git+https://gitlab.com/fdroid/fdroidserver.git
```

Once installation is done, we can now install ruby;
To install ruby, we run the following command
 
```
sudo pacman -S ruby base-devel cmake pkgconf openssl libssh2 libgit2 zstd
```
Please note that since ruby 2.7 there might not be a bundle or bundler command. Rather, there might be bundler3.x and bundle3.x . To ensure consistency, alias the bash commands to bundle and bundler respectively. To alias the commands bundler3.3 and bundle3.3 as bundler and bundle respectively, run the command below.

But before running the following command assert that bundle command doesn't run, only when you write bundle3.x
you ascertain this by running

```
bundle -v 
bundler -v

4.0.6 #output

```

If it doesn't work, then try:

```bash
echo alias bundle=bundle3.3 >> ~/.bashrc && echo alias bundler=bundler3.3 >> ~/.bashrc && source ~/.bashrc
```
### Installing Fastlane

Create a directory, `fastlane-directory` and move into it by running the following command:

```bash
mkdir fastlane-directory && cd fastlane-directory
```

Inside the directory, create a file called `Gemfile` by running the command

```bash
touch Gemfile
```

And add the following content into the Gemfile

```Gemfile
source "https://rubygems.org"

gem "fastlane"
gem "bundler"
```
#### Fastlane installation

Next, we install the gems in the gemfile by running
```
bundler install
```

If you're Getting permission errors while installing, this is because bundler is installing the gems in the system path, this will likely break ruby in your system because it will conflict with pacman, the default package-manager for arch. To avoid this, you can edit the file where bundler should install the gems, by running this simple command; 

```
$ bundle config set --global path "$HOME/.bundle"
```
Running the command again, you will notice there are no errors.

This also installs Fastlane.

```bash
bundler install
```

TO confirm our fastlane is installed we run the following command 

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

The F-Droid Fastlane plugin is available on Github at https://github.com/PaulMayero/fastlane-plugin-fdroid . To have it installed in the initialized Fastlane project, execute the command below.

```bash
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
```

With the error above, you can solve it be running the command `bundle install` and the fdroid fastlane plugin will be succesfully installed. To verify its installation, run the command

```bash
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