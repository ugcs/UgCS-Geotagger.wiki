UgCS-Geotagger is a simple post-processing tool to inject precise coordinates (latitude, longitude, and altitude) into data files for various sensors (magnetometers, GPR. etc.).

![image](https://user-images.githubusercontent.com/21184180/121730064-e012e680-caf7-11eb-86cf-918827bb25d3.png)

**Main functions**:
* Takes coordinates + altitude from Position Solution Files and using time stamp injects them into data files (Files To Update)
* Interpolation of coordinates that do not have precise time
* SEG-Y files support (with GPR data)
* Time Offset for Position Solution Files to compensate time lag
* Custom templates support

**Templates**:

1. Data Files: 
    * SkyHub position.csv log
    * NMEA log (GPRMC and GNRMC messages) created by SkyHub
    * SENSYS MagDrone R3 data in CSV format
    * Geometrics MagArrow data in CSV format
    * potentially any CSV files using custom template

2. Position Solution Files
    * RTKLib .pos files
    * SkyHub position.csv logs
    * KlauPPK .pos files
