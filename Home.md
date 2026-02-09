Development and support for UgCS-GeoTagger has ended. All its functionality has been transferred to a new product, SPH Engineering GeoHammer - https://github.com/ugcs/GeoHammer/wiki. Please download and enjoy the new tool!

UgCS-Geotagger is a simple post-processing tool to inject precise coordinates (latitude, longitude, and altitude) into data files for various sensors (magnetometers, GPR, etc.).

![image](https://user-images.githubusercontent.com/21184180/121730064-e012e680-caf7-11eb-86cf-918827bb25d3.png)

**Main functions**:
* Takes coordinates + altitude from Position Solution Files and using timestamp injects them into data files (Files To Update)
* Interpolation of coordinates that do not have precise time
* SEG-Y files support (with GPR data)
* Time Offset for Position Solution Files to compensate time lag
* Custom templates support

**Templates**:

1. Data Files: 
    * [Echo sounder](https://integrated.ugcs.com/bathymetry) NMEA log (GPRMC and GNRMC messages) created by [UgCS SkyHub](https://integrated.ugcs.com/true-terrain-following)
    * [SENSYS MagDrone R3](https://integrated.ugcs.com/magnetometer-drone) data in CSV format
    * [Geometrics MagArrow](https://integrated.ugcs.com/magarrow-uas-deployable-magnetometer) data in CSV format
    * [UgCS SkyHub](https://integrated.ugcs.com/true-terrain-following) position.csv log
    * SEG-Y files with [GPR](https://integrated.ugcs.com/gpr) data
    * potentially any CSV files using custom template

2. Position Solution Files
    * RTKLib .pos files
    * [UgCS SkyHub](https://integrated.ugcs.com/true-terrain-following) position.csv logs
    * KlauPPK .pos files
