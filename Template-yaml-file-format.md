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
### 5.1. **comment-prefix** field
The symbol which uses to make a comment.
### 5.2. **separator** field
Applies to CSV type. The symbol to separate values from line in CSV file.
### 5.3. **decimal-separator** field
The symbol used to separate the integer part from the fractional part of a number written in decimal form. Options are ',' and '.'
### 5.4. **has-header** field
'true' if file has headers, otherwise false.
### 5.5. **column-lengths** field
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

