Homekeeper is an small ML project that running on Raspberry Pi and Arduino 

## Functions
1. Detect illuminance, sound, temperature, humidity using sensors
2. Detect abnormal behavior or state
## Hardware configuration
![HW config](https://github.com/LoveTube/homekeeper/blob/master/doc/hardware_configuration.png)
## Software configuration
* OS: linux
* main application (network, spistack....) : C++
* ML library : caffe2(maybe changed to tensorflow)
* Test suite : boost.test
* Network library : boost.asio and ... (TBD)
* Database : TBD (sqlite)
* logging : TBD (jornald)
* wifi : TBD
* iOS : swift or webapp



