# Installation

There are currently 2 ways to install Ic9. The first and easiest is to
download the binary zipped release. The Second and more involved way is
to clone the repository and build. The main benefit to building from source
is that you can switch branches and build the most recent code.

**Note: ** Either install method requires a recent version of Java 8 JRE
or JDK.

### From Zip File (Recommended)

The simplest way to install Ic9 is to download the most recent zipped
release at the link below.

[Ic9 Releases](https://github.com/ic9/ic9/releases)

Once you've downloaded the release file  extract the the contents to a location
you remember on your local drive. For Windows possibly C:\\ic9 and for *nix
maybe /opt/ic9.

Lastly bin links need to be setup. See the 'Configuring' section below.

IF all went well you should be able to run the commands below.

![IC9 Logo](https://github.com/ic9/ic9/wiki/img/Installation/ic9_postinstall_winders.png)


### Build From Source

#### Requirements
Building and usage requires Java version 8 or later. Has been tested with Oracle
Java 8 on Centos 6, Ubuntu 14 and Windows 8.1. Ant is required for the build and if you
want the Javascript docs built you'll need Node.js and JSdoc installed
prior to building. (sudo npm install -g jsdoc)

#### Building
After you've cloned the repo, cd into the directory and run the 'ant' command.
This should build everything required. If all went well you should have
everything build in the 'dist' folder. Both Java and Javascript documents are
built and placed in the 'dist/doc' folder.

Note: The js-doc task will fail if the Node.js and JSdoc dependencies aren't
met. No big deal, you just won't have the js docs built but they're available
online.

![IC9 Logo](https://github.com/ic9/ic9/wiki/img/Installation/ic9_build_winders.png)

#### Configuring
***nix:**
Create a symlinks to ic9 and ipm shell scripts.
```
$> sudo ln -s <path-to-ic9-dir>/dist/bin/ic9 /usr/bin/ic9
$> sudo ln -s <path-to-ic9-dir>/dist/bin/ipm /usr/bin/ipm
```

**Winders:**

Edit your environment variables and add the 'dist/bin' directory within Ic9 root
directory to your 'Path' variable. Once you set the variable any existing cmd.exe
or MSYS Windows will need to be closed and re-openend to pick up the new path. You
should be able to use Ic9 from within MSYS/Git Bash or from within cmd.exe.
