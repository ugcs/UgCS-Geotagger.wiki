Yaml template file contains following fields:
1. **name** - Displayable name of template.
2. **code** - Code of template.
3. **match-regex** - Applies to the first 10 not empty lines of the file to detect template.
4. **file-type** - Type of template for parsing data. Options are CSV, ColumnsFixedWidth and Segy.
5. **file-format** - Format of data file.
   * **comment-prefix** - The symbol which uses to make a comment.
   * **separator** - Applies to CSV type. The symbol to separate values from line in CSV file.
   * **decimal-separator** - The symbol used to separate the integer part from the fractional part of a number written in decimal form. Options are ',' and '.'
   * **has-header** - 'true' if file has headers, otherwise false.
   * **column-lengths** - Applies to ColumnsFixedWidth files. The length of every data column to parse information.
6. **data-mapping** - Mapping data from source file to data. Requierd fields (latitude, longitude, time and date or date-time)
   * **latitude** - Latitude data source.
   * **longitude** - Longitude data source.
   * **altitude** - Altitude data source.
   * **date** - Date data source.
   * **time** - Time data source.
   * **date-time** - DateTime data source.
   * **timestamp** - Timestamp data source.
   * **trace-number** - Trace number data source.
7. **skip-lines-to** - First Lines which do not contain any data and have to be skipped. 
   * **match-regex** - Skip lines until the first matching is found.
   * **skip-matched-line** - Skip matched line or not.

