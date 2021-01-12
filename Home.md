UgCS-PPK is a simple post processing tool to set precise geo coordinates (latitude, longitude and altitude).

![](https://raw.githubusercontent.com/ugcs/ugcs-ppk/implement-mvp/Documentation/src/img/ugcs-ppk.PNG)
**Main functions**:
* Inteprolation of coordinates which do not have precise time;
* SkyHub SGY files support;
* Time Offset for Position Solution Files (It is necessary when Position Solution files has different standards of time definition);
* Custom templates support;

**Supported Templates**:
1. File To Update: 
    * SkyHub position.csv log with GPR recorded data;
    * SkyHub position.csv log with GNSS recorded data;
    * NMEA log (GPRMC and GNRMC messages) created by SkyHub;
    * MagDrone data recorded via csv file;
    * MagArrow data recorded via csv file.
2. Position Solution Files
    * RTKLib .pos files;
    * SkyHub position.csv log with GPR recorded data;
    * SkyHub position.csv with NMEA recorded data;
    * SkyHub position.csv with Altimeter data.