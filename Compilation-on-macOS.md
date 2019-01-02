This document describes how to build Stellarium from sources on macOS. This process ought to improve over time.

The set of instructions was written for the 0.18.x and later releases and using an Intel machine with macOS High Sierra (10.13.6 at the moment).

## Warning

__Development versions of Stellarium are work in progress, and as such may produce an unstable program, may not work at all, or may not even compile.__

If you're new to the command line, you might also find [[Compilation on Linux Newbie]] interesting.

## Prepare macOS to build Stellarium

### First step: Install Apple Developer Tools

1. Install the latest version of Apple's Developer Tools: [https://developer.apple.com/xcode/](https://developer.apple.com/xcode/).

### Second step: Install Qt

#### Option 1 (preferred): With HomeBrew

1. Install HomeBrew, if you didn't yet. Follow instructions on: [https://brew.sh](http://brew.sh).
1. Install latest Qt: `$ brew install qt`
1. Add Qt to your PATH environment variable, adding to your `.bash_profile` file the following line:

   `export PATH=/usr/local/opt/qt/bin:$PATH`

#### Option 2: Using the distribution from the Qt Company

1. Install the [latest stable version of Qt](https://www.qt.io/download-qt-installer) (5.12.0 at the moment), or use the [offline installer](http://download.qt.io/official_releases/qt/5.12/5.12.0/qt-opensource-mac-x64-5.12.0.dmg).
1. Add Qt5 to your PATH environment variable, adding to your `.bash_profile` file the following line:

   `export PATH=~/Qt/5.12/clang_64/bin:$PATH`

### Third step: Install CMake and Git

You need some tools to build Stellarium on macOS. CMake and Git are required, Gettext is optional. There are (at least) two simple options to install these tools on macOS. Choose only one of them (HomeBrew or MacPorts).

#### Option 1 (preferred): With HomeBrew

Simpler, lighter and safer (doesn't need `sudo`) than MacPorts.

1. Install HomeBrew, if you didn't yet. Follow instructions on: [https://brew.sh](http://brew.sh).
1. Install CMake: `$ brew install cmake`
1. Install Git: `$ brew install git`
1. (optional) Install (and link) Gettext: `$ brew install gettext; brew link gettext --force`

#### Option 2: With MacPorts

1. Install MacPorts. Follow instructions on: [https://www.macports.org/install.php](https://www.macports.org/install.php)
1. Install CMake: `$ sudo port install cmake`
1. Install Git: `$ sudo port install git`

### Last step: Restart terminal session

Don't forget to restart your terminal session, so that your new `PATH` setting is taken in account.

## Build Stellarium

Create a build directory with your favorite shell (the following directory is just an example, you can pick any name and path you want)
```bash
$ mkdir -p ~/Documents/Development
$ cd ~/Documents/Development
```

### Get Stellarium source code

In that directory checkout the sources with the git command:
```bash
$ git clone https://github.com/Stellarium/stellarium.git
```
If you have already done it once, don't do it again: you have just to update your copy:
```bash
$ cd stellarium
$ git pull
```

#### Alternative method: extract the tarball or ZIP containing the source code:

Download the source code from [https://github.com/Stellarium/stellarium/releases](https://github.com/Stellarium/stellarium/releases).

Then launch this command in a terminal (don't forget to adapt the version number!):
```bash
$ tar zxf stellarium-0.18.0.tar.gz
```
You should now have a directory `stellarium-0.18.0` with the source code in it. Change its name to `stellarium`.

### Time to compile Stellarium

We setup the build directory
```bash
$ cd stellarium
$ mkdir -p builds/macosx
$ cd builds/macosx
```
We run cmake ([[Configure|see other configuration build options here]]) ...
```bash
$ cmake ../..
```
... or, if we want a _release_ build (instead of a _debug_ one), ...
```bash
$ cmake -DCMAKE_BUILD_TYPE=Release ../..
```
... and we compile (and make use of a few more cores the computer may have):
```bash
$ make -j6
```

## Packaging

### Build the macOS application

__IMPORTANT__: you should delete or move aside the old Stellarium.app before each new build:
```bash
$ rm -r Stellarium.app/
```
Then build the macOS application:
```bash
$ make install
$ make mac_app
```
You'll find now an application with the correct icon in the build directory. If the previous command throws errors, delete Stellarium.app and do it again prefixing the command with `sudo`.

The `mac_app` target includes a python script that makes use of `otool` and `install_name_tool` to:

- read the link dependencies of Stellarium.app/Contents/MacOS/stellarium,
- copy those dependencies into the app (.frameworks and .dylibs),
- recurse on those copied-in dependencies, stopping at a point where system libraries are called for.

### Create the DMG (Apple Disk Image)

```bash
$ mkdir Stellarium
$ cp -r Stellarium.app Stellarium
$ hdiutil create -format UDZO -srcfolder Stellarium Stellarium.dmg
```
