# Frequently Asked Questions

- Can the order of the keys be changed in the output?
- __Yes.__ Currently, changing the order of the keys in the JSON document will also change the order of the columns. (Tested on Node 10.xx)

***

- Can json-2-csv be used with promises?
- __Yes.__ The module was updated during version 1.x to support Bluebird's .promisify(...) and .promisifyAll(...) functionality.  Promises are fully supported - errors hit the `catch` block, and data will reach the `.then` or equivalent block.  Here's an example:

```javascript
let promise = require('bluebird'),
    converter = promise.promisifyAll(require('json-2-csv'));

let options = {
    KEYS : ['info.name', 'year']
};

let documents = [
    {
        "info": {
            "name": "Mike"
        },
        "coursesTaken": ["CS2500", "CS2510"],
        "year": "Sophomore"
    },
    {
        "info": {
            "name": "John"
        },
        "coursesTaken": ["ANTH1101", "POL2312", "MATH2142", "POL3305", "LAW2100"],
        "year": "Senior"
    }
];

converter.json2csvAsync(documents, options)
  .then(function (csv) { console.log(csv); })
  .catch(function (err) { throw err; });
```

***

- Can I specify the keys that I would like to have converted to CSV or JSON?
- __Yes.__ This is currently supported for both json2csv and csv2json.  Specify the keys in options.KEYS. Here's an example:

```javascript
let converter = require('json-2-csv');

let options = {
    KEYS : ['info.name', 'year']
};

let documents = [
    {
        "info": {
            "name": "Mike"
        },
        "coursesTaken": ["CS2500", "CS2510"],
        "year": "Sophomore"
    },
    {
        "info": {
            "name": "John"
        },
        "coursesTaken": ["ANTH1101", "POL2312", "MATH2142", "POL3305", "LAW2100"],
        "year": "Senior"
    },
    {
        "info": {
                    "name": "Joe"
        },
        "coursesTaken": [],
        "year": "Freshman"
    }
];

converter.json2csv(documents, function (err, csv) {
    if (!err) {
        return console.log(csv);
    }
    throw err;
}, options);
```

This prints out:

```csv
info.name,year
Mike,Sophomore
John,Senior
Joe,Freshman
```