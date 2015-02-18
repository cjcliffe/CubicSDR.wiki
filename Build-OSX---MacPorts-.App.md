# Mac App Build Instructions (using MacPorts):

Note: Currently requires branch osx-app-build https://github.com/cjcliffe/CubicSDR/tree/osx-app-build

### Build wxWidgets

Substitute your own user paths where appropriate. 

```
ccliffe$ mkdir ~/Dev
ccliffe$ mkdir ~/Dev/wxWidgets-build
ccliffe$ cd ~/Dev
ccliffe$ wget http://sourceforge.net/projects/wxwindows/files/3.0.2/wxWidgets-3.0.2.tar.bz2/download
ccliffe$ tar -xvjpf wxWidgets-3.0.2.tar.bz2
... unpacking ...
ccliffe$ cd wxWidgets-3.0.2
ccliffe$ ./configure --with-opengl --disable-shared --enable-monolithic --with-libjpeg --with-libtiff --with-libpng --with-zlib --with-mac --disable-sdltest --enable-unicode --enable-display --enable-debug --disable-webkit --disable-webview --disable-webviewwebkit --with-macosx-version-min=10.9 --prefix=/Users/ccliffe/Dev/wxWidgets-staticlib CXXFLAGS="-std=c++0x" --with-libiconv=/usr
... configuring ...
ccliffe$ make && make install
... building, installing ...
```


### Install dependencies

```
ccliffe$ sudo port install rtl-sdr fftw-3-single liquid-dsp
.. installing ..
```

### Build CubicSDR
```
ccliffe$ cd ~/Dev
ccliffe$ git clone https://github.com/cjcliffe/CubicSDR.git
.. cloning ..
ccliffe$ cd CubicSDR/cmake_build
ccliffe$ cmake ../ -DwxWidgets_CONFIG_EXECUTABLE=~/Dev/wxWidgets-build/bin/wx-config -DCMAKE_BUILD_TYPE=Release -DBUNDLE_APP=1 -DCPACK_BINARY_DRAGNDROP=1
... generating ...
-- Build files have been written to: .../CubicSDR/cmake_build
ccliffe$ make install
.. compiling ..
```

CubicSDR.app should now be built as x64/CubicSDR.app
