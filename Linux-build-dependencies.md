(Taken from old Wiki)

Stellarium needs a few things to be installed on your system before you can build it. 

 
 - [CMake](http://www.cmake.org/)  cmake 
 Version 2.8.11 required for Stellarium 0.13.0 and above; Version 2.8.12 (3.1.3 better) required for Stellarium 0.13.3 and above.
 - [GNU C Compiler](https://gcc.gnu.org/) gcc
 Or compatible alternative (''clang'').
 - [GNU C++ Compiler](https://gcc.gnu.org/) g++
 Or compatible alternative (''clang++'').
 - [OpenGL](https://www.opengl.org/) libgl1-mesa-dev
 - [Zlib](http://www.zlib.net) zlib1g-dev 
 
 - [Qt](http://www.qt.io/) >= 5.4.0 Packages: 
   * qtdeclarative5-dev, qtdeclarative5-dev-tools,  libqt5declarative5, qtquick1-5-dev, qtquick1-qml-plugins needed to build Stellarium prior version 0.15.0
   * qtscript5-dev, libqt5svg5-dev, qttools5-dev-tools, qttools5-dev, libqt5opengl5-dev, 
   * libqt5serialport5-dev (Needed when Telescope Control plugin and/or GPS support enabled; See notes below.)
   * GPS for Qt5: qtpositioning5-dev, libgps-dev (''Optional.''. Needed to build GPS support. )
   * Multimedia for Qt5: qtmultimedia5-dev, libqt5multimedia5-plugins (''Optional.''. Needed to build audio support. )
 - [gettext](https://www.gnu.org/software/gettext/) gettext (''Optional.'' Required for developers for extract of lines for translation. No required for users who want to test the application.)
 - [Doxygen](http://doxygen.org/) doxygen (''Optional''. If you want to build the API documentation you will need this.)
 - [Graphviz](http://www.graphviz.org/) graphviz (''Optional''. Required to build the API documentation and include fancy class diagrams.)
 - [Git](https://git-scm.com) git to access the code repository

### Linux users:
If your distribution separates libraries into normal and development version, *make sure you also get the development ones* (e.g. in Debian/Ubuntu, the '''-dev''' packages).

Debian/Ubuntu users can install all these dependencies in one go by running this command in a terminal:
<pre><nowiki>
 sudo apt-get install build-essential cmake zlib1g-dev libgl1-mesa-dev libdrm-dev gcc g++ \
      graphviz doxygen gettext git qtbase5-dev \
      qtscript5-dev libqt5svg5-dev qttools5-dev-tools qttools5-dev \
      libqt5opengl5-dev qtmultimedia5-dev libqt5multimedia5-plugins \
      libqt5serialport5 libqt5serialport5-dev qtpositioning5-dev libgps-dev \
      libqt5positioning5 libqt5positioning5-plugins
</nowiki></pre>

On CentOS 7.4 (First attempt 2018/March! Unfinished yet. No libgps? -- sorry):
<pre><nowiki>
sudo yum install cmake gcc \
     graphviz doxygen gettext git qtbase5-dev \
     qt5-qttools-devel.x86_64 qt5-qtscript-devel.x86_64 
     qt5-qtdeclarative-devel.x86_64 qt5-qtmultimedia-devel.x86_64 \
     qt5-qtserialport-devel.x86_64 qt5-qtlocation-devel.x86_64 
</nowiki></pre>
LibINDI complains about some missing C99 flag. You may need to disable Telescope plugin in the CMakeFile.txt, or solve this and report your solution please. Also note that qDebug() reporting fails giving information about OpenGL on this system. 

## Latest Qt Libraries for Linux distros which don't have them in the repos

Stellarium tracks the recent Qt releases fairly closely and as such many Linux distribution repositories do not contain an up-to-date enough version for building Stellarium.  In the case of Ubuntu, the ''backports'' repository is often good enough, but there may be a need to install it "outside" your package manager.   Here's how.

The Qt development team provides binary installers.  If you want to build Qt yourself from source, this is fine but it will take a ''long'' time.  We recommend the following procedure for manually installing the latest Qt (required: 5.4 or above at the moment):
* Download the Linux/X11 package from [http://www.qt.io/download-open-source/ here].  Choose 32/64 bit as appropriate.
* Install it to <code>/opt/Qt5</code>
* When you want to build Stellarium, execute these commands to set up the environment so that the new Qt is used (for 64-bit package):
<pre><nowiki>
 export QTDIR=/opt/Qt5/5.4/gcc_64
 export PATH=$QTDIR/bin:$PATH
 export LD_LIBRARY_PATH=$QTDIR/lib:$LD_LIBRARY_PATH
</nowiki></pre>
* After installation, you should write a script which sets <code>LD_LIBRARY_PATH</code> and then calls Stellarium:
<pre><nowiki>
 #!/bin/sh
 export QTDIR=/opt/Qt5/5.4/gcc_64
 export LD_LIBRARY_PATH=$QTDIR/lib:$LD_LIBRARY_PATH
 ./stellarium
</nowiki></pre>

Once these essentials are installed the compile should progress with no more problems.

## Qt versions:

* Stellarium 0.13.0 required Qt version 5.1.0 or above for building.
* Stellarium 0.13.1 and 0.13.2 required Qt version 5.2.0 or above for building.
* Stellarium 0.13.3 required Qt version 5.3.0 or above for building (Or, if you disable Scenery3D plugin you can reduce Qt version to 5.2.0).
* Stellarium 0.15.2 required Qt version 5.3.0 or above (recommended: 5.4) for building.
* Stellarium HEAD (as of V0.16.0) required Qt version 5.4.0 or above for building.
