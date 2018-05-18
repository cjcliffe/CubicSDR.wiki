Windows7/Windows 8.1/10, Visual Studio 64-bit: -- improvements welcome.

# Overview

This guide describes how to build CubicSDR together with its dependencies and some common SoapySDR modules (support for SDR hardware).
While the focus is on Visual Studio 2017, it works also for Visual Studio 2015. The 2017 version is just a better 2015 version in every way, so use this one preferably. 
Visual Studio 2017 also has a better optimizing compiler which may result a faster CubicSDR.

Interesting point, VS2017 produces binaries compatible with VS2015 ones, so there is no point of not using VS2017.

Alternatively if you don't want to compile anything and install pre-built binaries instead of an almost up to date CubicSDR (typically a month-old), you can install the amazing [PothosSDR distribution](https://github.com/pothosware/PothosSDR/wiki/Tutorial) (Rsources / Download installer) 

# Install Visual Studio Community 2017

If you don't already have Visual Studio 2017 you can install the free Microsoft "Visual Studio Community 2017" version available from https://www.visualstudio.com/downloads/ which was used for this guide.

During installation with the 'Visual Studio Installer' make sure you select at least the `C++ Desktop development` category or you'll be unable to compile the project due to the missing C++ tools. Alternatively, you can select more focused `Individual Components` for a finer-grained installation.

# Build wxWidgets

Download https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.1/wxWidgets-3.1.1.zip and unzip it to somewhere such as C:\MSVCDev\wxWidgets-3.1.1\

Navigate to C:\MSVCDev\wxWidgets-3.1.1\build\msw\ (or wherever you extracted) and open wx_vc15.sln.

Choose `Release` and `x64` for the build configuration and "Build Solution".  All *should* compile successfully and you can close the project.
This configuration effectively builds wxWidgets as static library, later linked to CubicSDR.	 

# Install CMake:
    
Download CMake from:

* http://www.cmake.org/download/

For this guide I've used:

* https://cmake.org/files/v3.11/cmake-3.11.2-win64-x64.msi

As recommended, uninstall the older CMake version first if present, then just install CMake with default or preferred options.

# Install SoapySDR

Download ZIP or clone SoapySDR from https://github.com/pothosware/SoapySDR to C:\MSVCDev\SoapySDR

* Launch CMake, set source path to C:/MSVCDev/SoapySDR/
* Set destination to C:/MSVCDev/SoapySDR_win64/
* Click "Configure" and choose "Visual Studio 15 2017 Win64" and Finish
* Click "Generate"

Open "Developer Command Prompt for VS2017" by right-clicking and "Run as Administrator".

From the prompt:

```
C:\> cd C:\MSVCDev\
C:\MSVCDEV> cmake --build SoapySDR_win64 --config Release --target install
... Bunch of building ...
    0 Error(s)
```

Update your system environment variables (Search "enviornment variables" in windows 8/10 search) and append the following to the Path variable:

```
;C:\Program Files\SoapySDR\bin
```


# Build CubicSDR:

* Clone or download ZIP from https://github.com/cjcliffe/CubicSDR/ to C:\MSVCDev\CubicSDR
* Run CMake GUI
* Choose C:\MSVCDev\CubicSDR for source.
* Choose C:\MSVCDev\CubicSDR_win64 for build folder.
* Click Configure.
* Choose "Visual Studio 15 2017 Win64" and Finish.
* Set wxWidgets_ROOT_DIR to "C:\MSVCDev\wxWidgets-3.1.1".
* Set wxWidgets_LIB_DIR to "C:\MSVCDev\wxWidgets-3.1.1\lib\vc_x64_lib".

Configure variables to indicate CubicSDR that modules files will be searched in the `[CubicSDR executable]\modules` directory:

* Set BUILD_INSTALLER to 1 (selected)
* Set BUNDLE_SOAPY_MODS to 1 (selected)
* Set BUNDLED_MODS_ONLY to 1 (selected)
* Click Configure again, all should be good, then Generate.
* Navigate to C:\MSVCDev\CubicSDR_win64\ in explorer and open CubicSDR.sln.
- Once open select "Release" and "x64" build configuration and then "Build Solution" (F6)
- CubicSDR.exe should now be in the output folder (i.e. C:\MSVCDev\CubicSDR_win64\x64\) and ready to run (minus support modules).

# Build Support Modules and dependencies

## Libusb and friends

`libusb` is a low-level USB 'driver' used by the `librtlsdr` used in turn by the SoapySDR module below to talk to the hardware. There are 2 way to get them:

Easiest way: use a pre-compiled `librtlsdr` binary which also package `libusb` from the [librtlsdr Releases](https://github.com/librtlsdr/librtlsdr/releases) page and choose the "x64" version.

Or re-compile both libraries : (not complete)
* Clone or download https://github.com/libusb/libusb to C:\MSVCDev\libusb and build it using `C:\MSVCDev\libusb\msvc\libusb_2017.sln` choosing the `Release` and `x64` configuration. 
* Clone or download https://github.com/librtlsdr/librtlsdr to C:\MSVCDev\librtlsdr 
* Launch CMake, set source path to C:/MSVCDev/librtlsdr/
* Set destination to C:/MSVCDev/librtlsdr_win64/
* Click "Configure" and choose "Visual Studio 15 2017 Win64" and Finish
* Set LIBUSB_INCLUDE_DIR to C:/MSVCDev/libusb/
* Set LIBUSB_LIBRARIES to C:/MSVCDev/libusb/x64/Release/dll/libusb-1.0.lib
* Set THREADS_PTHREADS_INCLUDE_DIR to (TBD)
* Set THREADS_PTHREADS_WIN32_LIBRARY to (TBD)
* Click "Configure" again and then click "Generate"

Open "Developer Command Prompt for VS2017" by right-clicking and "Run as Administrator".

From the prompt:

```
C:\> cd C:\MSVCDev\
C:\MSVCDEV> cmake --build librtlsdr_win64 --config Release --target install
... Bunch of building ...
    0 Error(s)
```

Either way, copy the files `rtlsdr.dll` and `libusb-1.0.dll` in the `C:\MSVCDev\CubicSDR_win64\x64\` directory where CubicSDR can find them.

## SoapyRTLSDR

* Clone or download ZIP from https://github.com/pothosware/SoapyRTLSDR to C:\MSVCDev\SoapyRTLSDR
* Go to [librtlsdr Releases](https://github.com/librtlsdr/librtlsdr/releases) page and download the "x64" version, then unpack it to C:\MSVCDev\rtl-sdr-release\
* Copy C:\MSVCDev\rtl-sdr-release\x64\libusb-1.0.dll and C:\MSVCDev\rtl-sdr-release\x64\rtlsdr.dll to C:\Program Files\SoapySDR\bin
* Launch CMake, set source path to C:/MSVCDev/SoapyRTLSDR/
* Set destination to C:/MSVCDev/SoapyRTLSDR_win64/
* Click "Configure" and choose "Visual Studio 14 2015 Win64" and Finish
* Set RTLSDR_INCLUDE_DIR to C:/MSVCDev/rtl-sdr-release/
* Set RTLSDR_LIBRARY to C:/MSVCDev/rtl-sdr-release/x64/rtlsdr.lib
* Click "Configure" again and then click "Generate"

Open "Developer Command Prompt for VS2015" by right-clicking and "Run as Administrator".

From the prompt:

```
C:\> cd C:\MSVCDev\
C:\MSVCDEV> cmake --build SoapyRTLSDR_win64 --config Release --target install
... Bunch of building ...
    0 Error(s)
```
Copy the generated module file `rtlsdrSupport.dll` in the C:\MSVCDev\CubicSDR_win64\x64\modules directory where CubicSDR can find it.

## SoapySDRPlay

* Clone or download ZIP from https://github.com/pothosware/SoapySDRPlay to C:\MSVCDev\SoapySDRPlay
* Download "Windows API & Hardware Driver Installer" from http://sdrplay.com/windows.html and install it with defaults.
* Copy C:\Program Files\MiricsSDR\API\x64\mir_sdr_api.dll to C:\Program Files\SoapySDR\bin


Open "Developer Command Prompt for VS2015" by right-clicking and "Run as Administrator".

From the prompt:

```
C:\> cd "C:\Program Files\MiricsSDR\API\x64"
C:\Program Files\MiricsSDR\API\x64>dumpbin /exports mir_sdr_api.dll > mir_sdr_api.def
```

Leave prompt open and edit the .def file down so it looks like this; remove some lines and prefixes and add "EXPORTS" at the top.

(reference only, these are the functions at the time of this instruction)
```
EXPORTS
mir_sdr_ApiVersion
mir_sdr_DownConvert
mir_sdr_Init
mir_sdr_ReadPacket
mir_sdr_ResetUpdateFlags
mir_sdr_SetDcMode
mir_sdr_SetDcTrackTime
mir_sdr_SetFs
mir_sdr_SetGr
mir_sdr_SetGrParams
mir_sdr_SetParam
mir_sdr_SetRf
mir_sdr_SetSyncUpdatePeriod
mir_sdr_SetSyncUpdateSampleNum
mir_sdr_SetTransferMode
mir_sdr_Uninit
```

From the prompt:

```
C:\Program Files\MiricsSDR\API\x64>lib /MACHINE:x64 /def:mir_sdr_api.def /OUT:mir_sdr_api.lib
Microsoft (R) Library Manager Version 14.00.23026.0
Copyright (C) Microsoft Corporation.  All rights reserved.

   Creating library mir_sdr_api.lib and object mir_sdr_api.exp
C:\Program Files\MiricsSDR\API\x64>
```

* Launch CMake, set source path to C:/MSVCDev/SoapySDRPlay/
* Set destination to C:/MSVCDev/SoapySDRPlay_win64/
* Click "Configure" and choose "Visual Studio 14 2015 Win64" and Finish
* Click "Generate"

From the prompt:

```
C:\> cd C:\MSVCDev\
C:\MSVCDEV> cmake --build SoapySDRPlay_win64 --config Release --target install
... Bunch of building ...
    0 Error(s)
```
Copy the generated module file `sdrPlaySupport.dll` in the C:\MSVCDev\CubicSDR_win64\x64\modules directory where CubicSDR can find it.
