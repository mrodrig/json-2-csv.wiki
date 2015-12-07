# Frequently Asked Questions

- Can the order of the keys be changed in the output?
- __Yes.__ Currently, changing the order of the keys in the JSON document will also change the order of the columns. (Tested on Node 10.xx)

***

- Can I specify the keys that I would like to have converted to CSV or JSON?
- __Yes.__ This is currently supported for both json2csv and csv2json.  Specify the keys in options.KEYS. Here's an example:

```javascript
var converter = require('json-2-csv');

var options = {
    KEYS : ['info.name', 'year']
};

var documents = [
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