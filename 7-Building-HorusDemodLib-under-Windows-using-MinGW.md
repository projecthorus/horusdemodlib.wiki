**This page is mainly intended as a memory aid when building this library manually under Windows. The automated Travis build should mean that there is no need to manually perform these build steps**

**Note horusdemodlib since 0.6.0 has wheels for Windows so compiling horusdemodlib shouldn't be required anymore**

Follow these steps:

1. Install target Python version
1. Download and install [mingw-w64 from winlibs](https://winlibs.com).
1. Add the mingw-w64 programs to the system PATH variable (eg. add this string `C:\mingw64\bin`)
1. Download horusdemodgui using git or by downloading a zip archive and unzipping it
1. Open a Windows PowerShell / Command Prompt and navigate to the folder where you just put horusdemodgui
1. Add a file like this as `setup.cfg`
```
[build]
compiler = mingw32
```
1. Execute the following commands:
```
pip install .
```