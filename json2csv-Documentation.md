# json2csv

## Usage

```javascript
json2csv(array, callback, options)
```
## Options

* `array` - An array of JSON documents to be converted to CSV.
* `callback` - A function of the form `function (err, csv)`; 
  * This function will receive any errors and/or the string of CSV generated.
* `options` - (Optional) A JSON document specifying any of the following key value pairs:
  * `DELIMITER` - Document - Specifies the different types of delimiters
    * `FIELD` - String - Field Delimiter. 
      * Default: `','`
    * `ARRAY` - String - Array Value Delimiter. 
      * Default: `';'`
    * `WRAP` - String - Wrap values in the delimiter of choice (e.g. wrap values in quotes). 
      * Default: `''`
    * `EOL` - String - End of Line Delimiter. 
      * Default: `'\n'`
  * `PREPEND_HEADER` - Boolean - Should the auto-generated header be prepended as the first line in the CSV?
    * Default: `true`
  * `SORT_HEADER` - Boolean - Should the header keys be sorted in alphabetical order? 
    * Default: `false`
  * `EMPTY_FIELD_VALUE` - String - Value for fields without data _when not checking schemas_.
    * Default: `'null'`
  * `TRIM_HEADER_FIELDS` - Boolean - Should the header fields be trimmed? 
    * Default: `false`
  * `TRIM_FIELD_VALUES` - Boolean - Should the field values be trimmed? 
    * Default: `false`
  * `CHECK_SCHEMA_DIFFERENCES` - Boolean - Should all documents have the same schema?
    * Default: `true`
    * Note: Change this to `false` if some documents are missing certain fields and you still want to convert the data.
  * `KEYS` - Array - Specify the keys (as strings) that should be converted. 
    * Default: `null`
    * If you have a nested object (ie. {info : {name: 'Mike'}}), then set options.KEYS to ['info.name']
    * If you want all keys to be converted, then specify ```null``` or don't specify the option to utilize the default.

## Examples

### Simple Example

```javascript
var converter = require('json-2-csv');

var documents = [
    {
        Make: 'Nissan',
        Model: 'Murano',
        Year: '2013',
        Specifications: {
            Mileage: '7106',
            Trim: 'S AWD'
        }
    },
    {
        Make: 'BMW',
        Model: 'X5',
        Year: '2014',
        Specifications: {
            Mileage: '3287',
            Trim: 'M'
        }
    }
];

var json2csvCallback = function (err, csv) {
    if (err) throw err;
    console.log(csv);
};

converter.json2csv(documents, json2csvCallback);
```

The above code prints out:

```csv
Make,Model,Year,Specifications.Mileage,Specifications.Trim
Nissan,Murano,2013,7106,S AWD
BMW,X5,2014,3287,M
```

### Advanced Example

```javascript
var converter = require('json-2-csv');

var options = {
    DELIMITER : {
        WRAP : '"', // Double Quote (") character
        FIELD: ',', // Comma field delimiter
        ARRAY: ';', // Semicolon array value delimiter
        EOL  : '\n' // Newline delimiter
    },
    PREPEND_HEADER : true,
    SORT_HEADER    : false,
    TRIM_HEADER_FIELDS: true,
    TRIM_FIELD_VALUES:  true,
    KEYS: ['Make', 'Model', 'Year', 'Specifications.Mileage', 'Specifications.Trim']
};

var documents = [
    {
        Make: 'Nissan',
        Model: ' Murano ', // Note: This value has additional padding which can be trimmed
        Year: '2013',
        Specifications: {
            Mileage: '7106',
            Trim: ''
        }
    },
    {
        Make: 'BMW',
        Model: 'X5',
        Year: '2014',
        Specifications: {
            Mileage: '3287',
            Trim: 'M'
        }
    }
];

var json2csvCallback = function (err, csv) {
    if (err) throw err;
    console.log(csv);
};

converter.json2csv(documents, json2csvCallback, options);
```

The above code prints out:

```csv
"Make","Model","Year","Specifications.Mileage","Specifications.Trim"
"Nissan","Murano","2013","7106",""
"BMW","X5","2014","3287","M"
```