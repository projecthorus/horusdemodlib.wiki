**This page is mainly intended as a memory aid when building this library manually under Windows. The automated Travis build should mean that there is no need to manually perform these build steps**

Follow these steps:

1. Download and execute the [CMake Win32 Installer](http://www.cmake.org/download/). Make sure to set the PATH variable during installation
1. Download and install [mingw-w64](https://mingw-w64.org/doku.php/download/mingw-builds). The default options work
1. Add the mingw-w64 programs to the system PATH variable (eg. append this string `C:\Program Files (x86)\mingw-w64\i686-4.9.2-posix-dwarf-rt_v4-rev2\mingw32\bin`)

1. Download horusdemodgui using git or by downloading a zip archive and unzipping it
1. Open a Windows PowerShell / Command Prompt and navigate to the folder where you just put horusdemodgui
1. Execute the following commands:
```
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
mingw32-make
```
If all goes well you should now have libhorus.dll in the build/src directory.

### Issues
This doesn't build completely statically, and the following DLLs seem to be required for this dll to work on other Windows installs:
* libgcc_s_seh-1.dll
* libwinpthread-1.dll
* libstdc++-6.dll (maybe...)

TODO: Incorporate the fixes for this described here: https://stackoverflow.com/questions/18138635/mingw-exe-requires-a-few-gcc-dlls-regardless-of-the-code