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
6. **data-mapping** - 
   * **latitude** - The symbol which uses to make a comment.
   * **longitude** - The symbol which uses to make a comment.
   * **altitude** - The symbol which uses to make a comment.
   * **date** - The symbol which uses to make a comment.
   * **time** - The symbol which uses to make a comment.
   * **date-time** - The symbol which uses to make a comment.
   * **timestamp** - The symbol which uses to make a comment.
   * **trace-number** - The symbol which uses to make a comment.
7. **skip-lines-to** - 
   * **match-regex** - The symbol which uses to make a comment.
   * **skip-matched-line** - The symbol which uses to make a comment.

