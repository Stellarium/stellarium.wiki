(Taken from the old wiki. Only build instructions for VS2013/Qt5)

This is the instruction for building Windows 32/64-bit version of Stellarium using Microsoft Visual Studio 2013 and Qt5 (VC 2013). See below for instructions to build with QtCreator.

## Installation of development tools & libraries
For building Stellarium from source code you need some required tools and libraries.

### Microsoft Visual Studio 2013
You need to download and install [VS Express 2013 for Desktop](https://www.microsoft.com/en-US/download/details.aspx?id=44914) (or "better" - e.g. Professional) from Microsoft website.

### Git

To get the source code of Stellarium you need to install some git environment. Git for Windows seems ok, or the Git Bash and Git GUI, whatever seems suitable for you.

### Qt5
Stellarium needs Qt5 for building. You can get latest version of Qt from website of [Qt Project](http://www.qt.io/). We recommend to use Qt 5.6.3 or later, now in the archives section, which you can get [here](http://download.qt.io/official_releases/qt/5.6/5.6.3/qt-opensource-windows-x86-msvc2013-5.6.3.exe) - Qt 5.6.3 (VS 2013) for 32-bit Windows or [here](http://download.qt.io/official_releases/qt/5.6/5.6.3/qt-opensource-windows-x86-msvc2013_64-5.6.3.exe) - Qt 5.6.3 (VS 2013) for 64-bit Windows.

''Note:'' for following steps we will use path <tt>C:\Qt5</tt> as directory with installed Qt5 framework.

### CMake
Stellarium uses [CMake](http://cmake.org/) for configuration of the project and we recommended use [CMake 3.4.1 or better](http://cmake.org/cmake/resources/software.html).

## Configuring the build environment

After installing all required libraries and tools you should configure the build environment.

Add <tt>C:\Qt5</tt> to PATH variable - you should add string <tt>C:\Qt5\5.5\msvc2013\;C:\Qt5\5.5\msvc2013\bin;C:\Qt5\5.5\msvc2013\lib;C:\Qt5\5.5\msvc2013\include</tt> for 32-bit or <tt>C:\Qt5\5.5\msvc2013_64\;C:\Qt5\5.5\msvc2013_64\bin;C:\Qt5\5.5\msvc2013_64\lib;C:\Qt5\5.5\msvc2013_64\include</tt> for 64-bit to PATH variable. 

''Note:'' After changes to the <tt>PATH</tt> variable you should reboot the computer to apply those changes.

## Getting source code
### Release versions

You can download the source code for the release versions from the sourceforge or github download area.  Save the file to the <tt>C:/Devel</tt> directory as example. The file name should be <tt>stellarium-0.15.2.tar.gz</tt> or similar. 
 
You will need a decompression program installed in Windows, for example [7-Zip](http://www.7-zip.org/).

The root of the source tree will be <tt>C:/Devel/stellarium</tt> for simplicity.

### Development versions from the Git repository

We use Git Bash as example. Check out the source by entering the folder where you want to have the stellarium source code.

The root of the source tree typically will be <tt>C:\Devel\stellarium</tt>.

You will first need to get the source code. 

<pre>
C:\Devel\stellarium> git clone https://github.com/Stellarium/stellarium
</pre>

When the source code has been loaded into your <code>C:\Devel\stellarium\stellarium</code> folder you can add any updates again from the Git Bash command line.

<pre>
C:\Devel\stellarium\stellarium> git pull
</pre>


## Building with QtCreator

Qt5 comes with its own very elaborate IDE which depends on Microsoft's Visual Studio compiler. You must have some version of Visual Studio (the free version is enough), and use the fitting version of Qt5. 

Inside QtCreator, you open the CMakeFile.txt inside stellarium's source directory. Default settings create a debug build with all useful plugins.

(TODO: Some special settings!)

Do not forget to load the [[Code Style File]]

## Building within VS2013

(HELP! These lines were moved from the old Wiki. I cannot confirm this process! gz2018-02-22)

# Open an Explorer and change directory into the root of the source tree, e.g.
#:<pre>C:\Devel\stellarium</pre>
# Make a build directory and change into it:
#:<pre>C:\Devel\stellarium\builds\msvc2013</pre>
# Run CMake<ref>If the compile fails with the error "can't find a particular file". Check the <tt>CMakeCache.txt</tt> file in the <tt>...\builds\msvc2013</tt> folder and make sure the variable/path/file is directed to the correct source.</ref> (you can use following [http://www.stellarium.org/wiki/index.php/Configuring_Build_Options configuring build options]):
#:http://www.stellarium.org/wikiimg/windows-msvc2013-cmake-gui.jpg
#:Steps on the screenshot above:
#:# Choose directory with source code of Stellarium
#:# Choose directory for building of Stellarium
#:# Configure project (e.g. you should choose version of compiler)
#:# Add special configure options:
#:#:# Add <tt>CMAKE_INSTALL_PREFIX</tt> and set <tt>C:\stellarium</tt>
#:#:# Add <tt>STELLARIUM_RELEASE_BUILD</tt> and set <tt>0</tt><ref>You need set value to <tt>0</tt> (<tt>false</tt>) to build development snapshot and set specific version number.</ref>
#:#:# Add <tt>STELLARIUM_VERSION</tt> and set <tt>0.14.73.0</tt><ref>We use format XX.YY.ZZ.BB for development snapshots, where XX - current major stable version, YY - current minor stable version, ZZ - current patch version, BB - current build version. E.g. first snapshot for version 0.15.0 will be have a number 0.14.50.0.</ref>
#:#:# Add <tt>ENABLE_MEDIA</tt> and set <tt>1</tt>
#:# Generate <tt>CMakeLists.txt</tt> file
# Open Microsoft Visual Studio Express 2013 for Desktop and compile project
#:http://www.stellarium.org/wikiimg/windows-msvc2013-express.jpg
#:Steps on the screenshot above:
#:# Open Stellarium project (''FILE -> Open Project... -> Stellarium'')
#:# Set the building mode (e.g. ''Release'')
#:# Choose ''stellarium'' in the Solution Explorer and make right click on it
#:# Run ''Build'' for ''stellarium''
#:# If building is O.K. - run ''Build'' for the ''INSTALL'' solution

This will place all the compiled files in <tt>C:\stellarium</tt>. From where they will be found when you run the installer program <tt>stellarium.iss</tt> after you install the Inno Setup Compiler.

## Doing a test run
If the build was successful, you can run the program without installing it, just to test everything is OK.  
Make sure your folder like <code>C:\Qt\Qt5.9.0\5.9\msvc2015_64\bin</code> is in PATH, so that the Qt DLLs will be found. Then add a Link from the code directory to <code>&lt;build-dir&gt;\src\stellarium.exe</code> which executes inside the source directory.


## Installing to your system

* First you need to find all the DLLs which Stellarium uses, and copy them to the root of the source tree:
* From the <tt>\Qt5\5.5\msvc2013\bin</tt> (or <tt>\Qt5\5.5\msvc2013_64\bin</tt> for 64-bit libraries) folder: <tt>Qt5Core.dll</tt>, <tt>Qt5Concurrent.dll</tt>, <tt>Qt5Declarative.dll</tt>, <tt>Qt5Gui.dll</tt>, <tt>Qt5Network.dll</tt>, <tt>Qt5OpenGL.dll</tt>, <tt>Qt5Widgets.dll</tt>, <tt>Qt5Sql.dll</tt>, <tt>Qt5SerialPort.dll</tt>, <tt>Qt5PrintSupport.dll</tt>, <tt>Qt5XmlPatterns.dll</tt>, <tt>icudt54.dll</tt>, <tt>icuin54.dll</tt>, <tt>icuuc54.dll</tt>, <tt>libEGL.dll</tt>, <tt>libGLESv2.dll</tt>, and <tt>d3dcompiler_46.dll</tt>;

* From the <tt>\Qt5\5.5\msvc2013\plugins\platforms</tt> (or <tt>\Qt5\5.5\msvc2013_64\plugins\platforms</tt> for 64-bit libraries) folder to the <tt>/platforms</tt> of the source tree: <tt>qwindows.dll</tt>
If you need a language other than English copy the <tt>stellarium\translations</tt> folder from <tt>C:\stellarium\share</tt> (or <tt>\program files\stellarium\share</tt> if you don't set <tt>CMAKE_INSTALL_PREFIX</tt> variable) to the stellarium source tree root folder.

Finally run ''Build'' for ''INSTALL'' solution in Visual Studio.

This will place all the necessary files in your program files folder stellarium where the installer expects to find them.

## Making the installer
(HELP ME! Verify/Update process in 2018!)

We use the Inno Setup Compiler to create the installer. These details are for builds source later than 6052

From http://www.jrsoftware.org download version 5.5.5 (unicode) or better, run it to install. 

If you have followed the above procedure the current git/cmake build will generate the necessary <tt>stellarium.iss</tt> file. Double click on it, then from the menu bar "build-compile". It will build the stellarium installer package and place it in a folder of the stellarium source tree root folder "installers"

Run the program generated and Stellarium will be installed in program files\stellarium or wherever you select and place an icon on the desktop.


