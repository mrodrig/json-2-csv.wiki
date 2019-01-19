# TypeScript

This code is almost identical to the regular NodeJS example, with just one change with regards to how the module is imported. In particular, this code is compiling and running successfully with the latest TypeScript compiler (3.2.4):

test.ts:
```javascript
import converter = require('json-2-csv');

let documents = [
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

let json2csvCallback = function (err, csv) {
    if (err) throw err;
    console.log(csv);
};

converter.json2csv(documents, json2csvCallback);
```

Compiled with:
```
$ tsc test.ts
```

Compiled file (test.js):
```javascript
"use strict";
exports.__esModule = true;
var converter = require("json-2-csv");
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
    if (err)
        throw err;
    console.log(csv);
};
converter.json2csv(documents, json2csvCallback);
```

## Async/Await Usage

```typescript
async function genCsv(data) {
    const csvData = await converter.json2csvAsync(data);
    console.log(data);
    return csvData;
}

genCsv(documents);
```