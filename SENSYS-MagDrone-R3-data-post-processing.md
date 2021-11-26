Injection of precise coordinates into SENSYS MagDrone R3 data consists of few steps:

- Export of R3 data into CSV (raw data output) format

- Inject precise coordinates from POS (position solution) file or using UgCS SkyHub position log

- Import processed CSV file back into MagDrone DataTool

- Export mag data in the required format

Below are all steps with screenshots

Test data set which can be used to reproduce steps described below - https://files.ugcs.com/s/YrrTiBspE77rzBi

1. Open MagDrone MDD file in SENSYS MagDrone DataTool

![image](https://user-images.githubusercontent.com/21184180/132344421-e0622ab1-d7c9-416d-9cbb-8879fe25d397.png)

2. Export data into CSV (raw data output) 

![image](https://user-images.githubusercontent.com/21184180/132344674-204f0720-bc6e-41f5-9d36-176dd5a7a712.png)

3. Start UgCS Geotagger

![image](https://user-images.githubusercontent.com/21184180/132345263-909e42eb-ad74-4c02-9f9d-c56c4b6fc722.png)

4. Drag & drop your POS or SkyHub position log files into the uppermost area, MagDrone R3 CSV file into "Drop data files here" label.

![image](https://user-images.githubusercontent.com/21184180/132346556-ce643c86-7541-41c5-8f42-1c8646dac8d1.png)

Note that you don't need to know what file with precise coordinates corresponds to the particular mag data file. You can drag&drop multiple files into each section and let UgCS Geotagger find a mapping between files.

Hint: MagDrone DataTool uses MDD file modification date to populate GPSDate column in CSV file. If the MDD file was copied/moved multiple times on its way from the magnetometer to the data processing computer, the modification date can be any. That will cause the wrong date in the CSV file, and Geotagger will not find a mapping between files with coordinates and mag data files. If that happens, you may open exported CSV file in notepad and using "search and replace" function replace the wrong date to right one.

5. Click "Process files". 

If you used SkyHub position log, and your drone was not equipped with RTK (or was not in RTK mode), you may see that 0 records were replaced:

![image](https://user-images.githubusercontent.com/21184180/132356860-29c03b6b-dabe-4011-b89f-109f475a861c.png)

To solve that problem you need to go to the folder where you extracted UgCS Geotagger, subfolder Mapping\PSFTemplates, and change the priority of template files.

![image](https://user-images.githubusercontent.com/21184180/132357462-88b85dd6-6d31-4fea-b19e-4312b798182a.png)

Rename file "1-SkyhubRTK.yaml" to "4-SkyhubRTK.yaml" and restart UgCS Geotagger. Drag & drop files again and check the detected type of file. On previous screenshots it was "SkyHub RTK":

![image](https://user-images.githubusercontent.com/21184180/132358713-c487c5b1-251c-4f2d-a88a-0e4117859dac.png)

Note: this is an annoying issue - if you will use an RTK-equipped drone afterward, you will need to change the priority of templates back. That will be fixed in future versions.

6. Click "Process" again. After successful processing, you will get a message with a number of replaced records:

![image](https://user-images.githubusercontent.com/21184180/132359294-bd18bcc9-6ac6-45c6-915b-8914d3efda6e.png)

Geotagger will generate output file in the same folder as folder of processed files:

![image](https://user-images.githubusercontent.com/21184180/132359451-f8e87dd3-a1a3-4ba3-915d-1f50d1b9b8ca.png)

7. Return to MagDrone DataTool and import generated CSV file:

![image](https://user-images.githubusercontent.com/21184180/132359644-18ca8598-cde3-435d-bca4-3fe744da8b90.png)

8. Enjoy the difference

![image](https://user-images.githubusercontent.com/21184180/132360021-428683c4-4001-4b9c-8b5f-368bdaa14252.png)

