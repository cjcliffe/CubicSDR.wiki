Installing SoapySDR for OSX/Linux:
===

```
git clone https://github.com/pothosware/SoapySDR.git
cd SoapySDR
mkdir build
cd build
cmake ..
make -j4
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
cmake ..
make
sudo make install
```

- Always ensure to update and build SoapySDR before building dependent projects.


Win32/Win64:
===

Working but CMakeLists support is incomplete; instructions and proper build files soon!