# csv2json

## Usage

```javascript
csv2json(csv, callback, options)
```
## Options

* `csv` - A string of CSV
* `callback` - A function of the form `function (err, array)`; This function will receive any errors and/or the array of JSON documents generated.
* `options` - (Optional) A JSON document specifying any of the following key value pairs:
  * `delimiter` - Document - Specifies the different types of delimiters
    * `field` - String - Field Delimiter. 
      * Default: `','`
    * `array` - String - Array Value Delimiter. 
      * Default: `';'`
    * `wrap` - String - The character that field values are wrapped in. 
      * Default: `''`
    * `eol` - String - End of Line Delimiter. 
      * Default: `'\n'`
  * `trimHeaderValues` - Boolean - Should the header fields be trimmed? 
    * Default: `false`
  * `trimFieldValues` - Boolean - Should the field values be trimmed? 
    * Default: `false`
  * `keys` - Array - Specify the keys (as strings) that should be converted. 
    * Default: `null`
    * If you have a nested object (ie. {info : {name: 'Mike'}}), then set options.KEYS to ['info.name']
    * If you want all keys to be converted, then specify `null` or don't specify the option to utilize the default.
[//]: # (  * `PARSE_CSV_NUMBERS` - Boolean - (TODO - Not Yet Implemented) Should numbers that are found in the CSV be converted to numbers? Default: `false`)

## Examples

### Simple Example

```javascript
var converter = require('json-2-csv');

var csv = "Make,Model,Year,Specifications.Mileage,Specifications.Trim\n" +
          "Nissan,Murano,2013,7106,S AWD\n" +
          "BMW,X5,2014,3287,M\n";

var csv2jsonCallback = function (err, json) {
    if (err) throw err;
    console.log(typeof json);
    console.log(json.length);
    console.log(json);
}

converter.csv2json(csv, csv2jsonCallback);
```

The above code prints out:

```text
object
2
[ { Make: 'Nissan',
    Model: 'Murano',
    Year: '2013',
    Specifications: { Mileage: '7106', Trim: 'S AWD' } },
  { Make: 'BMW',
    Model: 'X5',
    Year: '2014',
    Specifications: { Mileage: '3287', Trim: 'M' } } ]
```

### Advanced Example

```javascript
var converter = require('json-2-csv');

var options = {
    delimiter : {
        wrap  : '"', // Double Quote (") character
        field : ',', // Comma field delimiter
        array : ';', // Semicolon array value delimiter
        eol   : '\n' // Newline delimiter
    },
    trimHeaderFields : true,
    trimFieldValues  :  true,
    keys             : ['Make', 'Model', 'Year', 'Specifications.Mileage', 'Specifications.Trim']
};

var csv = 'Make,Model,Year,Specifications.Mileage,Specifications.Trim\n' +
          'Nissan, Murano ,2013,7106,\n' +   // Note: additional spacing around 'Murano' value
          'BMW,"X5,M",2014,3287,M\n';        // Note: internal comma in the second value "X5,M" 
                                             //       and optional quote delimiters

var csv2jsonCallback = function (err, json) {
    if (err) throw err;
    console.log(typeof json);
    console.log(json.length);
    console.log(json);
}

converter.csv2json(csv, csv2jsonCallback, options);
```

The above code prints out:

```text
object
2
[ { Make: 'Nissan',
    Model: 'Murano',
    Year: '2013',
    Specifications: { Mileage: '7106,', Trim: null } },
  { Make: 'BMW',
    Model: 'X5,M',
    Year: '2014',
    Specifications: { Mileage: '3287', Trim: 'M' } } ]
```