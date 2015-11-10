Windows 8.1/10, Visual Studio 64-bit: -- improvements welcome.

# Install Visual Studio Community 2015

If you don't already have Visual Studio 2015 you can install the free Microsoft "Visual Studio Community 2015" version available from https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx which was used for this guide.

# Build wxWidgets

- Download wxWidgets 3.0.2 from https://www.wxwidgets.org/downloads/ and unzip it to somewhere such as C:\MSVCDev\wxWidgets-3.0.2\
- Navigate to C:\MSVCDev\wxWidgets-3.0.2\build\msw\ (or wherever you extracted) and open wx_vc12.sln
- Choose "Release" and "x64" the build configuration and "Build Solution" 
- All should be compiled now, you can close project.
	 

# Install CMake:
    
Download CMake from:

    http://www.cmake.org/download/

For this guide I've used:

    https://cmake.org/files/v3.4/cmake-3.4.0-rc3-win32-x86.exe

Just install CMake with default or preferred options.


# Build CubicSDR: (incomplete, WIP)

- Clone or download zip from https://github.com/cjcliffe/CubicSDR/ to a folder of your choice.  I'll use C:\MSVCDev\CubicSDR
- Run CMake GUI
- Choose C:\MSVCDev\CubicSDR for source.
- Choose C:\MSVCDev\CubicSDR\cmake_build (or any output folder of your choice)
- Click Configure.
- Choose "Visual Studio 14 2015 Win64" and Finish.
- Note that both DirectSound and WASAPI are supported but DirectSound is enabled by default.
- Set wxWidgets_ROOT_DIR to "C:\MSVCDev\wxWidgets-3.0.2".
- Configure again, all should be good, then Generate.
- Navigate to your output folder (i.e. C:\MSVCDev\CubicSDR\cmake_build\) in explorer and open CubicSDR.sln.
- Once open select "Release" and "x64" build configuration and then run "Build Solution" (F7)
- CubicSDR.exe should now be in the output folder (i.e. C:\MSVCDev\CubicSDR\cmake_build\x64\) and ready to run.

