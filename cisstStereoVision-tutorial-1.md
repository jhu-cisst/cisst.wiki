[wiki:cisstStereoVisionTutorial Back to cisstStereoVision Tutorials]

# Introduction to the *cisst* libraries

* A collection of libraries to perform functions like
 * Basic linear algebra calculations (`cisstVector`)
 * Numerical methods, like SVD, Point-cloud registration, etc. (`cisstNumerical`)
 * Real-time computer vision (`cisstStereoVision`)
 * Handling various devices like trackers, haptic devices, etc. (SAW components, previously `cisstDevices`)
 * Robot control (`cisstRobot`)
 * Communication through networks (`cisstMultiTask`, `cisstOSAbstraction`, `cisstStereoVision`)
* Object-oriented C++ API
 * Some parts of the library are heavily templated [C++ templates (Wikipedia)](http://en.wikipedia.org/wiki/Template_(programming))
* Open source, available through an online github repository
* Platform independent (regularly tested on various Windows, Linux, and Mac OS X versions)
* Uses CMake to create compiler/platform dependent projects from source

----

# Windows specific pre-requisites

 * ''Microsoft'' [http://www.microsoft.com/visualstudio/en-us/ Visual Studio]
  * Integrated Development Environment (IDE) ([http://en.wikipedia.org/wiki/Integrated_development_environment see on Wikipedia]) for Microsoft Windows
  * Contains C++ compiler and building tools
  * Versions `VS2008` (9.0) and `VS2010` (10.0) are fully supported (`VS2005` ''(8.0) might also work'')
  * Get a legal copy from your lab administrator
 * ''Tools and external dependencies''
  * Download the '''CMake''' binary package from [http://cmake.org/cmake/resources/software.html cmake.org] and install it
  * '''ZLIB''', '''JPEG''' and '''PNG''' dependencies (optional)
   * Download the [http://unittest.lcsr.jhu.edu/cisst/downloads/cisst/ ZLIB, JPEG and PNG support libraries (zip)]
   * Decompress the ''zip'' file into a folder called `gnuwin32` inside your code dependencies folder (if you have one)
   * Add your `[dependencies]\gnuwin32\bin` folder into the ''$PATH'' (''Control Panel > System > Advanced > Environment variables'') as the '''first entry'''
   * You will need to restart the computer for the ''$PATH'' changes to take effect
  * '''OpenCV''' (optional)
   * '''Important''': Before installing ''OpenCV'', always make sure that any previous versions of the library have been properly removed from your system. If at any time ''CISST'' fails to find ''OpenCV'' on your system then try removing all previous ''OpenCV'' installations first, then reinstall the latest version from the website, finally re-generate the ''CISST'' project using ''CMake''.
   * Download the [http://sourceforge.net/projects/opencvlibrary/files/opencv-win/2.2/ binary package for win32-vs20xx] and install it to the ''default'' location
   * You will need to restart the computer for the ''environment variable'' changes to take effect

----

= Linux specific pre-requisites =

 * The following instructions apply to [http://www.ubuntu.com/ Ubuntu 9.04 or newer] distributions; it is recommended that you keep your OS version up-to-date
 * ''Tools and external dependencies''
  * Make sure that the latest version of the following software packages (and all of their dependencies) are installed using [http://en.wikipedia.org/wiki/Synaptic_(software) Synaptic Package Manager (Wikipedia)] (''System > Administration > Synaptic Package Manager''):

  ||subversion||libcv +dev||zlib +dev||gcc||
  ||cmake||libhighgui +dev||libjpeg +dev||g++||
  ||libx11 +dev||libcvaux +dev||libpng +dev|| ||
  ||libxv +dev||libdc1394 +dev|| || ||

 * ''Qt-Creator'' (optional)
  * Get the following packages (and all of their dependencies) using ''Synaptic'' if you are planning on using [http://qt.nokia.com/products/developer-tools/ Qt Creator] as your [http://en.wikipedia.org/wiki/Integrated_development_environment IDE (Wikipedia)]

  ||libqt4 +dev||qt-creator||

----

= Mac OS X specific pre-requisites =

 * ''Apple'' [http://developer.apple.com/technologies/tools/xcode.html XCode]
  * Integrated Development Environment (IDE) ([http://en.wikipedia.org/wiki/Integrated_development_environment see on Wikipedia]) for Apple platforms
  * Contains C++ compiler and building tools
  * How to install
   * ''XCode'' ships with every Mac purchase as an optional package; find it on one of the supplied DVDs
   * Also available as free download after signing in with your ''Apple ID'' or ''iTunes Account''
 * ''Tools and external dependencies''
  * In the followings we will assume that '''Mac OS X''' users have [http://www.macports.org/ MacPorts] installed
  * Once installed, enter the following commands in the terminal:
{{{
sudo port selfupdate
sudo port upgrade outdated
sudo port install opencv
sudo port install subversion
sudo port install libpng
sudo port install jpeg
}}}
  * '''Please note''': This installation process may take several hours to complete. If you need to interrupt the process, you may do that any time by pressing `CTRL+C`. In order to resume, just enter the last command that you previously terminated.
  * After all the above commands finish successfully, you will have all the external dependencies available on your computer that are required for the `cisstStereoVision` tutorial. However, you might need additional ''ports'' in the future to use with other CISST libraries.

----

= Introduction to Subversion (SVN) =

 * Online source code storage and management system
 * SVN server stores source code, tracks changes and merges simultaneous modifications
 * Available as a download in binary form on every platform:
  * '''Windows'''
   * [http://tortoisesvn.tigris.org/ TortoiseSVN]
   * SVN client with GUI
   * Integrated into Windows Explorer context menus
   * Features a great file comparison tool to show changes (diff)
  * '''Linux''', '''Mac OS X'''
   * How to install
    * '''Linux''': using ''apt-get'' or ''Synaptic''
    * '''Mac OS X''': using ''[http://www.macports.org/ MacPorts]'' (see previous paragraph)
   * Command line based tool; you will need to enter simple commands in the terminal

----

= Introduction to CMake =

 * Tool to create platform-specific compiler projects for platform-independent source code
 * Supports virtually all major compilers and [http://en.wikipedia.org/wiki/Integrated_development_environment IDEs (Wikipedia)], such as ''MS Visual C++'', ''XCode'' or ''Makefile''
 * '''Windows'''
  * Download as binary installer from [http://cmake.org/cmake/resources/software.html cmake.org]
  * Run it from the ''Start Menu''
  * All GUI based, no terminal commands required
 * '''Linux''', '''Mac OS X'''
  * Get it using ''apt-get'' or ''Synaptic'' on '''Linux'''
  * Get it using ''[http://www.macports.org/ MacPorts]'' on '''Mac OS X''' (see above)
  * Requires a simple terminal command to first create the project
  * Already existing projects are managed in the textual GUI similar to the '''Windows''' version
  * '''Note''': Command name is `ccmake` (not `cmake`)

----

= Separating the `source` and `build` trees =

 * In order to keep the CISST source code management simple, it is highly recommended that the build (compiler specific project) directories are created on the same level as the source code directory.
 * In the following example the directory `cisst` was created inside some main `code` directory, and inside `cisst` there is a single `source` directory for storing the source code and three different `build-xxx` directories for storing the compiler/platform specific projects for the single source code:

 [[Image(SVLTutorial_fig_folders.png)]]

 * However, for most users who use only one development platform, a single `build` directory will suffice:

 [[Image(SVLTutorial_fig_folders_simple.png)]]

----

= Downloading the CISST libraries from the SVN repository =

 * Before downloading the CISST source code, the appropriate `source` directory needs to be created (see previous paragraph)
 * '''Windows'''
  * In Windows Explorer, right click on the `source` directory
  * On the pop-up contextual menu select ''SVN Checkout...''
  * Enter the URL for the CISST repository
{{{
https://svn.lcsr.jhu.edu/cisst/trunk/
}}}
  * Make sure the ''Checkout directory'' is indeed your `source` directory
  * Click ''OK'' and wait until SVN finishes downloading the whole source code
 * '''Linux''', '''Mac OS X'''
  * Open a terminal
  * Change to the `source` directory
  * Enter the following command:
{{{
svn co https://svn.lcsr.jhu.edu/cisst/trunk .
}}}
  * Wait until SVN finishes downloading the whole source code

----

= Creating compiler specific projects using CMake =

 * '''Windows'''
  * '''Visual Studio'''
   1. Open ''CMake'' from the ''Start Menu''
   1. Set the location of your `source` directory
   1. Set the location of your `build` directory that you want to use for the ''Visual Studio'' project
   1. Click ''Configure''
   1. Select your compiler from the list, and wait until your CISST settings show up
   1. Check `CISST_BUILD_cisstStereoVision`
   1. Check `CISST_BUILD_EXAMPLES`
   1. Click ''Configure'', and wait until done
   1. Enable ''Advanced'' mode (just under the `build` directory field)
   1. Un-check all `CISST_BUILD_*_EXAMPLES` but keep `CISST_BUILD_cisstStereoVision_EXAMPLES` checked (we need only the stereo vision examples for this tutorial)
   1. Click ''Configure'', and wait until done
   1. Scroll down in the list to find the options called `CISST_SVL_HAS_*`
   1. `CISST_SVL_HAS_DIRECTSHOW` should appear to be already checked
   1. If you have ''OpenCV'' installed on your computer, either `CISST_SVL_HAS_OPENCV` or `CISST_SVL_HAS_OPENCV2` should appear to be already checked. (If you have ''OpenCV'' installed but none of these options are checked then see the paragraph ''Windows specific pre-requisites'' above for more information.)
   1. If you have the ''ZLIB+JPEG+PNG'' dependencies (see the paragraph ''Windows specific pre-requisites'') on your computer:
    a. Check `CISST_SVL_HAS_JPEG`, `CISST_SVL_HAS_PNG` and `CISST_SVL_HAS_ZLIB`
    a. Click ''Configure'', and wait until an error message shows up indicating that CMake failed to automatically find those dependencies
    a. Dismiss the error message dialog box
    a. Scroll down in the list and set the following options:
{{{
 JPEG_INCLUDE_DIR = [dependencies]\gnuwin32\include
 JPEG_LIBRARY     = [dependencies]\gnuwin32\lib\jpeg.lib
}}}
    a. Click ''Configure'', and wait until done
    a. ''CMake'' should automatically be able to find all your ''ZLIB+JPEG+PNG'' dependencies; the newly found locations will show up on top of the list in 
{{{
#!html
<font color="red">red</font>
}}} 
    a. Click ''Configure'', and wait until done
   1. You're all set: click '''Generate''' to create the ''Visual Studio'' project, then close ''CMake''.
 * '''Linux'''
  * '''makefile''' (no IDE)
   1. Open a terminal
   1. Change to the `build` directory
   1. Enter the following command:
{{{
ccmake ../source
}}}
   1. Press '`c`' to ''Configure''
   1. Set `CISST_BUILD_cisstStereoVision` to `ON`
   1. Set `CISST_BUILD_EXAMPLES` to `ON`
   1. Press '`c`' to ''Configure'', and wait until done
   1. Press '`t`' to enable ''Advanced'' mode
   1. Set all `CISST_BUILD_*_EXAMPLES` to `OFF` but keep `CISST_BUILD_cisstStereoVision_EXAMPLES` `ON` (we need only the stereo vision examples for this tutorial)
   1. Make sure `CISST_HAS_FLTK`, `CISST_HAS_QT` and `CISST_MTS_HAS_ICE` are all set to `OFF` (these are not needed for this tutorial)
   1. If you are running ''Linux'' as a guest operating system in a '''virtual machine''', set `CISST_SVL_HAS_XV` to `OFF` (''the `Xv` library might not be supported in your virtual machine'')
   1. Press '`c`' to ''Configure'', and wait until done (''CMake'' will automatically find all the dependencies for you)
   1. You're all set: press '`g`' to '''Generate''' the ''makefile'' project, then press '`q`' to quit ''CMake''.
  * '''Qt Creator'''
   1. Create a '''makefile''' project, as described above
   1. Open ''Qt Creator'' application (''Applications > Programming > Qt Creator'')
   1. In ''QT Creator'': select ''File > Open File or Project...''
   1. Navigate to your `source` directory and select the `CMakeLists.txt` file to open
   1. In the pop-up ''CMake Wizard'' window set your `build` directory, then click ''Next''
   1. On the next screen of the ''CMake Wizard'' click ''Run CMake'', and wait until done
   1. You're all set: click '''Finish''' to create the ''Qt Creator'' project
 * '''Mac OS X'''
  * '''XCode'''
   1. Open a terminal
   1. Change to the `build` directory
   1. Enter the following command:
{{{
ccmake -G Xcode ../source
}}}
   1. Press '`c`' to ''Configure''
   1. Set `CISST_BUILD_cisstStereoVision` to `ON`
   1. Set `CISST_BUILD_EXAMPLES` to `ON`
   1. If you are using ''Mac OS X 10.6.x (Snow Leopard)'' or newer, set `CMAKE_OSX_ARCHITECTURES` to `x86_64`
   1. Press '`c`' to ''Configure'', and wait until done
   1. Press '`t`' to enable ''Advanced'' mode
   1. Set all `CISST_BUILD_*_EXAMPLES` to `OFF` but keep `CISST_BUILD_cisstStereoVision_EXAMPLES` `ON` (we need only the stereo vision examples for this tutorial)
   1. Press '`c`' to ''Configure'', and wait until done (''CMake'' will automatically find all the dependencies for you)
   1. You're all set: press '`g`' to '''Generate''' the ''makefile'' project, then press '`q`' to quit ''CMake''.
  * '''makefile''' (no IDE) - same as for '''XCode''', except launch with the command line:
{{{
ccmake ../source
}}}

----

= Building CISST =

 * '''Windows'''
  * '''Visual Studio'''
   1. Open ''Visual Studio'' application in the ''Start Menu''
   1. In ''Visual Studio'': select ''File > Open > Project`/`Solution...''
   1. Select the file `[build]\cisst.sln` to open
   1. Select ''Build > Build Solution'' from the menu bar to start compilation
 * '''Linux'''
  * '''makefile'''
   1. Open a terminal
   1. Change to your `build` directory
   1. Compilation
    * For single-thread compilation, enter the command: `make`
    * For multi-thread compilation, enter the command (where `x` is the number of threads: `2`, `4`, `8`, etc.): `make -jx`
  * '''Qt Creator'''
   1. Make sure that the project was created by following the instructions in paragraph ''Creating compiler specific projects using CMake''
   1. Open ''Qt Creator'' application (''Applications > Programming > Qt Creator'')
   1. In ''QT Creator'': select ''File > Open File or Project...''
   1. Navigate to your `source` directory and select the `CMakeLists.txt` file to open
   1. Select ''Build > Build All'' from the menu bar to start compilation
 * '''Mac OS X'''
  * '''Xcode'''
   1. Open ''XCode'' application
   1. In ''XCode'': select ''File > Open...''
   1. Select the file `[build]\cisst.xcodeproj` to open
   1. Select ''Build > Build'' from the menu bar to start compilation
  * '''makefile''' - same as '''Linux-makefile'''

----

= Introduction to cisstStereoVision Filters and Streams =
[wiki:cisstStereoVisionTutorial See the main tutorial page]

----

[wiki:cisstStereoVisionTutorial Back to cisstStereoVision Tutorials]
