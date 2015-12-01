Building CubicSDR for Linux:
---

Basic build support:
```bash
$ sudo apt-get install git build-essential automake cmake
```

Base Dependencies: (debian)
```bash
$ sudo apt-get install libfftw3-dev libwxgtk3.0-dev libpulse-dev
```

Build and install SoapySDR
```bash
$ git clone https://github.com/pothosware/SoapySDR.git
$ cd SoapySDR
SoapySDR$ mkdir build
build$ cd build
build$ cmake .. -DCMAKE_BUILD_TYPE=Release
build$ make
build$ sudo make install
build$ sudo ldconfig
build$ SoapySDRUtil --info #test SoapySDR install
```

Build and install liquid-dsp
```bash
$ git clone https://github.com/jgaeddert/liquid-dsp
liquid-dsp$ cd liquid-dsp
liquid-dsp$ ./bootstrap.sh
liquid-dsp$ ./configure
liquid-dsp$ make
liquid-dsp$ sudo make install
liquid-dsp$ sudo ldconfig
```

Build CubicSDR
```bash
$ git clone https://github.com/cjcliffe/CubicSDR.git
CubicSDR$ cd CubicSDR
CubicSDR$ mkdir build
CubicSDR$ cd build
build$ cmake ../
build$ make
# Note if you're on 32-bit linux it will be in x86/
build$ cd x64/
x64$ ./CubicSDR
```

Install CubicSDR (and launcher)
```bash
build$ sudo make install
```


Un-install CubicSDR
```bash
build$ sudo make uninstall
```

If you do not meet the requirements for libgl1-mesa-dev 
because of one of the following packages:
libcheese7, libclutter. 
run the following command:

```bash
$ sudo apt-get install  libglew-dev libcheese7 libcheese-gtk23 libclutter-gst-2.0-0 libcogl15 libclutter-gtk-1.0-0 libclutter-1.0-0  xserver-xorg-input-all
```


Support Modules
---


SoapyRTLSDR (similar to other Soapy modules):
```bash
$ sudo apt-get install librtlsdr-dev
$ git clone https://github.com/pothosware/SoapyRTLSDR.git
$ cd SoapyRTLSDR
SoapyRTLSDR$ mkdir build
SoapyRTLSDR$ cd build
build$ cmake .. -DCMAKE_BUILD_TYPE=Release
build$ make
build$ sudo make install
build$ sudo ldconfig
# should now show RTL-SDR device if connected
build$ SoapySDRUtil --probe     
```

SoapySDRPlay (similar to other Soapy modules):

** Note: requires API from http://sdrplay.com/linux.html to be installed first.
```bash
$ git clone https://github.com/pothosware/SoapySDRPlay.git
$ cd SoapySDRPlay
SoapySDRPlay$ mkdir build
SoapySDRPlay$ cd build
build$ cmake .. -DCMAKE_BUILD_TYPE=Release
build$ make
build$ sudo make install
build$ sudo ldconfig
build$ SoapySDRUtil --probe
```

- Always ensure to update, build and install SoapySDR before building dependent projects.
