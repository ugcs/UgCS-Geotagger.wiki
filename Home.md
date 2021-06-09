UgCS-Geotagger is a simple post-processing tool to inject precise coordinates (latitude, longitude, and altitude) into data files for various sensors (magnetometers, GPR. etc.).

![](https://raw.githubusercontent.com/ugcs/ugcs-ppk/main/Documentation/src/img/ugcs-ppk.PNG)
**Main functions**:
* Interpolation of coordinates that do not have precise time;
* SEG-Y files support (with GPR data);
* Time Offset for Position Solution Files to compensate time lag;
* Custom templates support;

**Templates**:
1. Data File To Update: 
    * SkyHub position.csv log;
    * NMEA log (GPRMC and GNRMC messages) created by SkyHub;
    * SENSYS MagDrone R3 data in CSV format;
    * Geometrics MagArrow data in CSV format.
2. Position Solution Files
    * RTKLib .pos files;
    * SkyHub position.csv logs;
    * KlauPPK .pos files.
