Building CubicSDR for Linux:
---

Basic build support:
```
sudo apt-get install git build-essential automake cmake
```

Base Dependencies: (debian)
```
sudo apt-get install libfftw3-dev libwxgtk3.0-dev libwxgtk3.0-dbg
```

Build and install SoapySDR
```
git clone https://github.com/pothosware/SoapySDR.git
cd SoapySDR
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
sudo ldconfig #only needed on linux systems
SoapySDRUtil --info
```

Build and install liquid-dsp
```
git clone https://github.com/jgaeddert/liquid-dsp

cd liquid-dsp
./bootstrap.sh
./configure
make
sudo make install
sudo ldconfig
cd ..
```

Build CubicSDR
```
git clone https://github.com/cjcliffe/CubicSDR.git
cd CubicSDR
mkdir build
cd build
cmake ../
make
cd x64
./CubicSDR
```

If you do not meet the requirements for libgl1-mesa-dev 
because of one of the following packages:
libcheese7, libclutter. 
run the following command:

```
sudo apt-get install  libglew-dev libcheese7 libcheese-gtk23 libclutter-gst-2.0-0 libcogl15 libclutter-gtk-1.0-0 libclutter-1.0-0  xserver-xorg-input-all
```


Support Modules
---


SoapyRTLSDR (similar to other Soapy modules):
```
sudo apt-get install librtlsdr-dev
git clone https://github.com/pothosware/SoapyRTLSDR.git
cd SoapyRTLSDR
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
sudo ldconfig
SoapySDRUtil --probe
```

SoapySDRPlay (similar to other Soapy modules):
```
git clone https://github.com/pothosware/SoapySDRPlay.git
cd SoapySDRPlay
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
sudo ldconfig
SoapySDRUtil --probe
```

- Always ensure to update, build and install SoapySDR before building dependent projects.
