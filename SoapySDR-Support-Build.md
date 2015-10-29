Building soapysdr-support branch dependencies.
===

Installing SoapySDR for OSX/Linux:
---

SoapySDR itself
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


SoapyRTLSDR (similar to other Soapy modules):
```
git clone https://github.com/pothosware/SoapyRTLSDR.git
cd SoapyRTLSDR
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
sudo ldconfig #only needed on linux systems
SoapySDRUtil --probe
```

- Always ensure to update and build SoapySDR before building dependent projects.


Win32/Win64:
---

Working but CMakeLists support is incomplete; instructions and proper build files soon!