# csv2json
Part of NPM Package: `json-2-csv`

## Usage

```javascript
csv2json(csv, (err, jsonObjs) => { ... }, options)
// or ...
csv2jsonAsync(csv, options)
    .then((jsonObjs) => { ... })
    .catch((err) => { ...});
```
## Options

* `csv` - A string of CSV
* `callback` - A function of the form `function (err, array)`; This function will receive any errors and/or the array of JSON documents generated.
* `options` - (Optional) A JSON document specifying any of the following key value pairs:
  * `delimiter` - Document - Specifies the different types of delimiters
    * `field` - String - Field Delimiter. 
      * Default: `,`
    * `wrap` - String - The character that field values are wrapped in. 
      * Default: `"`
    * `eol` - String - End of Line Delimiter. 
      * Default: `\n`
  * `excelBOM` - Boolean - Does the CSV contain a unicode character prepended in order to allow Excel to open a UTF-8 encoded file with non-ASCII characters present?
    * Default: `false`
  * `keys` - Array - Specify the keys (as strings) that should be converted. 
    * Default: `null`
    * If you have a nested object (ie. `{info : {name: 'Mike'}}`), then set this to `['info.name']`
    * If you want all keys to be converted, then specify `null` or don't specify the option to utilize the default.
  * `trimHeaderFields` - Boolean - Should the header fields be trimmed? 
    * Default: `false`
  * `trimFieldValues` - Boolean - Should the field values be trimmed? 
    * Default: `false`

## Promises

Prefer to use promises? Not a problem. There's a version of csv2json, specifically csv2jsonAsync(csv, options) which provides the same functionality and options, but returns a Promise instead of requiring a callback.

## Examples

### Simple Example

```javascript
let converter = require('json-2-csv');

let csv = "Make,Model,Year,Specifications.Mileage,Specifications.Trim\n" +
          "Nissan,Murano,2013,7106,S AWD\n" +
          "BMW,X5,2014,3287,M\n";

let csv2jsonCallback = function (err, json) {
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
    Year: 2013,
    Specifications: { Mileage: 7106, Trim: 'S AWD' } },
  { Make: 'BMW',
    Model: 'X5',
    Year: 2014,
    Specifications: { Mileage: 3287, Trim: 'M' } } ]
```

### Promise Example

```javascript
let converter = require('json-2-csv');

let csv = "Make,Model,Year,Specifications.Mileage,Specifications.Trim\n" +
          "Nissan,Murano,2013,"7,106",S AWD\n" +
          "BMW,X5,2014,"3,287",M\n";

converter.csv2jsonAsync(csv)
    .then(console.log)
    .catch((err) => console.log('ERROR: ' + err.message));
```

The above code prints out:

```text
[ { Make: 'Nissan',
    Model: 'Murano',
    Year: 2013,
    Specifications: { Mileage: '7,106', Trim: 'S AWD' } },
  { Make: 'BMW',
    Model: 'X5',
    Year: 2014,
    Specifications: { Mileage: '3,287', Trim: 'M' } } ]
```

### Advanced Example

```javascript
let converter = require('json-2-csv');

let options = {
    delimiter : {
        wrap  : '"', // Double Quote (") character
        field : ',', // Comma field delimiter
        eol   : '\n' // Newline delimiter
    },
    trimHeaderFields : true,
    trimFieldValues  : true,
    keys             : ['Make', 'Model', 'Year', 'Specifications.Mileage', 'Specifications.Trim']
};

let csv = 'Make,Model,Year,Specifications.Mileage,Specifications.Trim\n' +
          'Nissan, Murano ,2013,"7,106",\n' +   // Note: additional spacing around 'Murano' value
          'BMW,X5,2014,"3,287",M\n';            // Note: comma inside the mileage value: "3,287"

let csv2jsonCallback = function (err, json) {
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
    Year: 2013,
    Specifications: { Mileage: '7,106', Trim: null } },
  { Make: 'BMW',
    Model: 'X5, M',
    Year: 2014,
    Specifications: { Mileage: '3,287', Trim: 'M' } } ]
```