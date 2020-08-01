Welcome to the skytraq-datalogger wiki!

In 2008 I bought a Skytraq DL-65 bluetooth GPS data logger (55 Euro). The provided software to read tracks from the device is a Windows program the "GPS Photo Tagger" from iTravel-Tech. But since I do not use Windows I needed a software for Linux to download track and configure the device.

When you connect the data logger via USB you can see that it uses a PL2303 USB-serial converter. Without any further software you can dump the NMEA data stream: `cat /dev/ttyUSB0`.

My device contains a SkyTraq Venus 6 GPS receiver. Older data loggers contain a Venus 5 GPS receiver. Those should also work with my program. The SkyTraq Venus uses a binary protocol to communicate with the host. As the time of writing this I found several documents with the specification online:

- *Application Note AN0003 - Binary Messages Of SkyTraq Venus 5 GPS Receiver* - this describes how to configure the GPS receiver itself [skytraq_AN0003_v3_binary_message.pdf](http://www.mr-lee-catcam.de/BINARY/skytraq_AN0003_v3_binary_message.pdf)
- *Application Note AN0008 - Data Logging Extension For Venus 5 GPS Receiver* - configuration and download of tracks from the data logger [AN0008_v048_ datalog extesion.pdf](https://web.archive.org/web/20110816051012/http://www.nabble.com/attachment/17855164/1/AN0008_v048_%20datalog%20extesion.pdf)

More difficult than downloading the raw track data from the device was the decryption of that binary data. There are two kind of entries, a long 18 byte entry and a short 8 byte entry. AN0008 describes when a long entry instead of the usual short entry is written. The long entry contains this information:

- speed (km/h) 8 bit
- number of week (GPS time) 12 bit
- time of week (GPS time) 20 bit
- ECEF x-axis 24 bit
- ECEF y-axis 24 bit
- ECEF z-axis 24 bit

A short entry contains the speed and differences to its preceding entry (short or long):

- speed (km/h) 8 bit
- time difference 16 bit
- ECEF x-axis difference
- ECEF y-axis difference
- ECEF z-axis difference
