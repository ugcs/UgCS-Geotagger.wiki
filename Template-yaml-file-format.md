Yaml template file contains following fields:

## 1. **name**
Displayable name of template.

> Example:
>```ruby
>  # Displayable name of template.
>  name: "SkyHub external GNSS"
>```
:memo: That field is mandatory.

## 2. **code**
Code of template.
> Example:
>```ruby
>  # Code of template.
>  code: "magdrone"
>```
Based on this field, a special parser is applied.
* "magdrone" - mag drone csv parser.
* "nmea" - nmea csv parser.
* any other code value - generic csv parser.

:memo: That field is mandatory.

## 3. **match-regex**
Applies to the first 10 not empty lines of the file to detect template.
> Example:
>```ruby
>  # Applies to the first 10 not empty lines of the file to detect template.
>  match-regex: "^.*RTKPOST-QT ver.+ Emlid b33$"
>```
:memo: That field is mandatory.

## 4. **file-type**
Type of template for parsing data. Options are CSV and ColumnsFixedWidth.
> Example:
>```ruby
>  # Type of template for parsing data.
>  file-type: CSV
>```

Possible values:
* CSV - csv file.
* ColumnsFixedWidth - fixed width columns position file.

:memo: That field is mandatory.

## 5. **file-format**
Format of data file.
> Example of file-type: CSV:
>```ruby
>  # Type of template for parsing data. Options are CSV and ColumnsFixedWidth
>  file-type: CSV
>  file-format:
>  # Applies to CSV type. 'true' if file has headers, otherwise false
>    has-header: true
>    # The symbol which uses to make a comment
>    comment-prefix: '#'
>    # The symbol used to separate the integer part from the fractional part of a number written in decimal form. Options are ',' and '.'
>    decimal-separator: '.'
>    # Applies to CSV type. The symbol to separate values from line in CSV file;
>    separator: ','
>```

> Example of file-type: ColumnsFixedWidth:
>```ruby
>  # Type of template for parsing data. Options are CSV and ColumnsFixedWidth
>  file-type: ColumnsFixedWidth
>  file-format:
>  # The symbol which uses to make a comment
>    comment-prefix: '%'
>  # The symbol used to separate the integer part from the fractional part of a number written in decimal form. Options are ',' and '.'
>    decimal-separator: '.'
>  # Applies to ColumnsFixedWidth files. The length of every data column to parse information
>    column-lengths: [23, 15, 15, 11, 4, 4, 9, 9, 9, 9, 9, 9, 7]
>```

:memo: That field is mandatory.

This field is complex and contains the following fields in its composition.

### **comment-prefix**
The symbol which uses to make a comment.
### **separator**
Applies to CSV type. The symbol to separate values from line in CSV file.
### **decimal-separator**
The symbol used to separate the integer part from the fractional part of a number written in decimal form. Options are ',' and '.'
### **has-header**
'true' if file has headers, otherwise false.
### **column-lengths**
Applies to ColumnsFixedWidth files. The length of every data column to parse information.
## 6. **data-mapping** field
Mapping data from source file to data. Requierd fields (latitude, longitude, time and date or date-time)
### 6.1. **latitude** field
Latitude data source.
### 6.2. **longitude** field
Longitude data source.
### 6.3. **altitude** field
Altitude data source.
### 6.4. **date** field
Date data source.
### 6.5. **time** field
Time data source.
### 6.6. **date-time** field
DateTime data source.
### 6.7. **timestamp** field
Timestamp data source.
### 6.8. **trace-number** field
Trace number data source.
## 7. **skip-lines-to** field
First Lines which do not contain any data and have to be skipped. 
### 7.1. **match-regex** field
Skip lines until the first matching is found.
### 7.2. **skip-matched-line** field
Skip matched line or not.

