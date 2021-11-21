Injection of precise coordinates into Geometrics MagArrow data consists of just 2 steps:

* Export of MagArrow data into CSV (raw data output) format

* Inject precise coordinates from POS (position solution) file or UgCS SkyHub position log

Below are all steps with screenshots

We will use this dataset - https://files.ugcs.com/s/FCLXJ9HbmicgXBm

1. Export MagArrow data into CSV files

2. Start UgCS Geotagger

3. Drag & drop CSV files with mag data into the "Files to update" section

4. Drag & drop your POS or SkyHub position.csv files into the "Position Solution Files" section

You don't need to care about the mapping between position information files and data files - UgCS Geotagger will find a correlation, but you need to check that every data file is "Partially covered" at least.

![image](https://user-images.githubusercontent.com/21184180/142762750-407d26f6-baa7-42a5-b99a-053af2c6f4f2.png)

5. Click "Process files". All your data files will be processed one by one, after each file you will see a message box with the number of updated records

![image](https://user-images.githubusercontent.com/21184180/142762906-ec3fcfa8-e104-4ca9-afbf-f605517511f2.png)

6. Check the directory with your mag data, for every processed file you will see the file with "-precise" in the file name

![image](https://user-images.githubusercontent.com/21184180/142762945-3239db46-4a56-43d1-b5e3-6dc2dc80a4da.png)

7. Enjoy the difference. Yellow track - original files, red - with refined coordinates

![image](https://user-images.githubusercontent.com/21184180/142762975-99626bd7-5a09-4b1f-a063-7c81cec99840.png)



