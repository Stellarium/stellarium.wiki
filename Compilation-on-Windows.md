This is the instruction for building Windows 32/64-bit version of Stellarium using Microsoft Visual Studio 2017 and Qt5 (VC 2017). See below for instructions to build with QtCreator. You can use VS 2015 also, but cannot 2013. If you use VS 2015, your QT msvc version, Path, cmake compiler, and so on are all used by 2015.

## Installation of development tools & libraries
For building Stellarium from source code you need some required tools and libraries.

### Microsoft Visual Studio 2017
You need to download and install [VS 2017 Community](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15) (or "better" - e.g. Professional) from Microsoft website.

### Git

To get the source code of Stellarium you need to install some git environment. Git for Windows seems ok, or the Git Bash and Git GUI, whatever seems suitable for you. But it is not necessary. You can [Download Source Code](https://github.com/Stellarium/stellarium/archive/master.zip) by web.

### Qt5
Stellarium needs Qt5 for building. You can get latest version of Qt from website of [Qt Project](http://www.qt.io/). We recommend to use Qt 5.9 or later, now in the archives section, which you can get Qt from [this](https://www.qt.io/download-qt-installer?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5). It is online installer using web. When you excute installer, you should select checkbox. Entire QT 5.11 is not necessary. But you must select QT Script and msvc2017 among so many checkboxs.

**Note:** for following steps we will use path <tt>C:\Qt\Qt5.11.0</tt> as directory with installed Qt5 framework.


### CMake
Stellarium uses [CMake](http://cmake.org/) for configuration of the project and we recommended use [CMake 3.4.1 or better](http://cmake.org/cmake/resources/software.html).

## Configuring the build environment

After installing all required libraries and tools you should configure the build environment.

Add <tt>C:\Qt\Qt5.11.0</tt> to PATH variable - you should add string <tt>C:\Qt\Qt5.11.0\msvc2017\;C:\Qt\Qt5.11.0\msvc2017\bin;C:\Qt\Qt5.11.0\msvc2017\lib;C:\Qt\Qt5.11.0\msvc2017\include</tt> for 32-bit or <tt>C:\Qt\Qt5.11.0\msvc2017_64\;C:\Qt\Qt5.11.0\msvc2017_64\bin;C:\Qt\Qt5.11.0\msvc2017_64\lib;C:\Qt\Qt5.11.0\msvc2017_64\include</tt> for 64-bit to PATH variable. 

**Note:** After changes to the <tt>PATH</tt> variable you should reboot the computer to apply those changes.

## Getting source code
### Release versions

You can download the source code for the release versions from the sourceforge or github download area.  Save the file to the <tt>C:/Devel</tt> directory as example. The file name should be <tt>stellarium-0.18.0.tar.gz</tt> or similar. 
 
You will need a decompression program installed in Windows, for example [7-Zip](http://www.7-zip.org/).

The root of the source tree will be <tt>C:/Devel/stellarium</tt> for simplicity.

### Development versions from the Git repository

We use Git Bash as example. Check out the source by entering the folder where you want to have the stellarium source code.

The root of the source tree typically will be <tt>C:\Devel\stellarium</tt>.

You will first need to get the source code. 

`C:\Devel\stellarium> git clone https://github.com/Stellarium/stellarium`

Actually, This is enough for build. If you want lower size and faster building, then use below.

`C:\Devel\stellarium> git clone --depth 1 https://github.com/Stellarium/stellarium`

When the source code has been loaded into your <code>C:\Devel\stellarium\stellarium</code> folder you can add any updates again from the Git Bash command line.

`C:\Devel\stellarium\stellarium> git pull`

## Building with QtCreator

Qt5 comes with its own very elaborate IDE which depends on Microsoft's Visual Studio compiler. You must have some version of Visual Studio (the free version is enough), and use the fitting version of Qt5. 

Inside QtCreator, you open the CMakeFile.txt inside stellarium's source directory. Default settings create a debug build with all useful plugins. In the Projects tab (button in vertical left bar), you should at least configure Debug and Release builds.

For unclear reasons, QtCreator may not create the configured directories, you have to create them yourself. (Note the message in the "general output" tab in the bottom, when settings have been written to some temp folder, you should create the build directories yourself.)

(TODO: Some further settings!)

Do not forget to load the [Code Style File](http://stellarium.org/files/ide/stellarium-ide.xml) ([TAR.GZ](http://stellarium.org/files/ide/stellarium-ide.xml.tgz)) in Extras/Settings/C++/Coding style. 

## Building with VS2017

### CMake

* Choose directory with source code of Stellarium 
* Choose directory for building of Stellarium Configure project (e.g. you should choose version of compiler) 
* Add below options (You can add option by clicking Add Entry button)

<pre>Name Type Value</pre>
<pre>CMAKE_INSTALL_PREFIX  PATH  C:\stellarium </pre>
<pre>STELLARIUM_RELEASE_BUILD  BOOL  0(not checked)</pre>
<pre>ENABLE_MEDIA  BOOL  1</pre>
To build development snapshot and set specific version number
<pre>STELLARIUM_VERSION  STRING  0.14.73.0 </pre>
We use format XX.YY.ZZ.BB for development snapshots, where XX - current major stable version, YY - current minor stable version, ZZ - current patch version, BB - current build version. 

E.g. first snapshot for version 0.15.0 will be have a number 0.14.50.0. 


* After that, Click Configure and then Click Generate.

If CMake the compile fails with the error "can't find a particular file",
Check the CMakeCache.txt file in the ...\builds\msvc2017 folder and make sure the variable/path/file is directed to the correct source. 

### Visual Studio Build
* Click Open Project button on Cmake GUI or You can Excute <tt>C:\Devel\stellarium\builds\msvc2017\Stellarium.sln</tt>
* Change Build mode from Debug to Release
* Right click <tt>stellarium</tt> soultion among many solutions.
* Build
* If building is O.K. - run ''Build'' for the ''INSTALL'' solution

This will place all the compiled files in <tt>C:\stellarium</tt>. From where they will be found when you run the installer program <tt>stellarium.iss</tt> after you install the Inno Setup Compiler.

## Doing a test run
If the build was successful, you can run the program without installing it, just to test everything is OK.  
Make sure your folder like <code>C:\Qt\5.11.0\msvc2017_64\bin</code> is in PATH, so that the Qt DLLs will be found. Then add a Link from the code directory to <code>&lt;build-dir&gt;\src\stellarium.exe</code> which executes inside the source directory.


## Making the installer

* First you need to find all the DLLs which Stellarium uses, and copy them to the root of the source tree(<tt>C:\Devel\stellarium\stellarium</tt>)
* From the <tt>\Qt\5.11.0\msvc2017\bin</tt> (or <tt>\Qt\5.11.0\msvc2017_64\bin</tt> for 64-bit libraries) folder: <tt>Qt5Core.dll</tt>, <tt>Qt5Concurrent.dll</tt>, <tt>Qt5Gui.dll</tt>, <tt>Qt5Network.dll</tt>, <tt>Qt5OpenGL.dll</tt>, <tt>Qt5Widgets.dll</tt>, <tt>Qt5Sql.dll</tt>, <tt>Qt5SerialPort.dll</tt>, <tt>Qt5PrintSupport.dll</tt>, <tt>Qt5XmlPatterns.dll</tt>, <tt>icudt54.dll</tt>, <tt>libEGL.dll</tt>, <tt>libGLESv2.dll</tt>, and <tt>d3dcompiler_47.dll</tt>;

* From the <tt>\Qt\5.11.0\msvc2017\plugins\platforms</tt> (or <tt>\Qt\5.11.0\msvc2017_64\plugins\platforms</tt> for 64-bit libraries) folder to the <tt>/platforms</tt> of the source tree

If you need a language other than English copy the <tt>stellarium\translations</tt> folder from <tt>C:\stellarium\share</tt> (or <tt>\program files\stellarium\share</tt> if you don't set <tt>CMAKE_INSTALL_PREFIX</tt> variable) to the stellarium source tree root folder.

This will place all the necessary files in your program files folder stellarium where the installer expects to find them.

We use the Inno Setup Compiler to create the installer. These details are for builds source later than 6052

* From http://www.jrsoftware.org download version 5.5.5 (unicode) or better, run it to install. 

If you have followed the above procedure the current git/cmake build will generate the necessary <tt>stellarium.iss</tt> file in <tt>C:\Devel\stellarium\builds\msvc2017</tt>. 
* Double click on it, then from the menu bar "build-compile". 
It will build the stellarium installer package and place it in a folder of the stellarium source tree root folder "installers". So you can find in <tt>C:\Devel\stellarium\stellarium\installers</tt>

Run the program generated and Stellarium will be installed in program files\stellarium or wherever you select and place an icon on the desktop.