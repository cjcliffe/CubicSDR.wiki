# OSX Build Instructions - (/w MacPorts):

### Install XCode

To get started you'll need to install XCode so that you have the compiler and build tools

### Build wxWidgets

Substitute your own user paths where appropriate. 

```
ccliffe$ mkdir ~/Dev
ccliffe$ mkdir ~/Dev/wxWidgets-build
ccliffe$ cd ~/Dev
ccliffe$ wget http://sourceforge.net/projects/wxwindows/files/3.0.2/wxWidgets-3.0.2.tar.bz2/download
ccliffe$ tar -xvjpf download
... unpacking ...
ccliffe$ cd wxWidgets-3.0.2
ccliffe$ ./configure --with-opengl --disable-shared --enable-monolithic --with-libjpeg --with-libtiff --with-libpng --with-zlib --with-mac --disable-sdltest --enable-unicode --enable-display --enable-propgrid --disable-webkit --disable-webview --disable-webviewwebkit --with-macosx-version-min=10.9 --prefix=/Users/<YOUR_USERNAME>/Dev/wxWidgets-staticlib CXXFLAGS="-std=c++0x" --with-libiconv=/usr
... configuring ...
ccliffe$ make && make install
... building, installing ...
```

### Build SoapySDR
```
git clone https://github.com/pothosware/SoapySDR.git
cd SoapySDR
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
SoapySDRUtil --info
```

### Install dependencies fftw-3 and liquid-dsp

You can use MacPorts or Brew for this part.

##### MacPorts:
```
ccliffe$ sudo port install fftw-3-single liquid-dsp cmake
.. installing ..
```
##### Homebrew:
```
ccliffe$ brew install fftw automake cmake
.. installing ..
ccliffe$ git clone https://github.com/jgaeddert/liquid-dsp.git
ccliffe$ cd liquid-dsp
liquid-dsp$ ./bootstrap.sh
liquid-dsp$ ./configure
.. configuring ..
liquid-dsp$ make
.. building ..
liquid-dsp$ sudo make install
.. installing ..
```



### Build CubicSDR
```
ccliffe$ git clone https://github.com/cjcliffe/CubicSDR.git
.. cloning ..
ccliffe$ cd CubicSDR/cmake_build
cmake_build$ cmake ../ -DwxWidgets_CONFIG_EXECUTABLE=/Users/<YOUR_USERNAME>/wxWidgets/wxWidgets-staticlib/bin/wx-config -DCMAKE_BUILD_TYPE=Release -DBUNDLE_APP=1 -DCPACK_BINARY_DRAGNDROP=1
... generating ...
-- Build files have been written to: .../CubicSDR/cmake_build
cmake_build$ cpack
.. compiling / bundling ..
```

CubicSDR.app should now be built as x64/CubicSDR.app as well as a .DMG bundle (and possibly some other default bundles)


Example Support Modules:
---

SoapyRTLSDR (similar to other Soapy modules):
```
sudo port install rtl-sdr
git clone https://github.com/pothosware/SoapyRTLSDR.git
cd SoapyRTLSDR
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
SoapySDRUtil --probe
```

SoapySDRPlay: (though usually latest SoapySDRPlay package will be available from www.sdrplay.com/mac.html)
```
git clone https://github.com/pothosware/SoapySDRPlay.git
cd SoapySDRPlay
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
SoapySDRUtil --probe
```

- Always ensure to update, build and install SoapySDR before building dependent projects.