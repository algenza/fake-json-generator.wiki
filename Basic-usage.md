# Schema Specification
Schema spec. is a json file contains rule for generating fake json data file.
Main part of schema spec. consist of ```type```,```properties```,```required```,```definitions```.
```sh
{
  "type": "object", // a string to determine that schema will create json object value must be "object"
  "properties": {}, // list of properties of generated fake json data
  "required": [], // will determine which properties are included in generated data. Only properties inside required will be generated.
  "definitions": {} //contains definition of a value so it can be used in multiple keys and multiple properties
}
```
## Example of Schema Specification
```sh
{
  "type": "object",
  "properties": {
    "users": {
      "type": "object",
      "minimum": 90,
      "maximum": 100,
      "properties": {
        "id": {
          "unique": true,
          "value": "faker.randomNumber"
        },
        "name": {
          "value": "faker.name"
        },
        "email": {
          "value": "faker.email"
        },
        "hallo": {
          "value": "hallo"
        },
        "phone": {
          "type": "array",
          "minimum": 1,
          "maximum": 1,
          "items": {
            "value": "faker.e164PhoneNumber"
          }
        }
      }
    },
    "companies" : {
      "type": "object",
      "minimum": 10,
      "maximum": 20,
      "properties":{
        "id": {
          "definition": "uniqueId"
        },
        "name": {
          "value": "faker.company"
        },
        "address": {
          "value": "faker.streetAddress"        
        }
      }
    }
  },
  "required": ["users","companies"],
  "definitions": {
    "uniqueId": {
      "unique": true,
      "value": "faker.randomNumber"
    }
  }
}
```
### type
Main part of schema spec. type values must be "object"
### properties
here you will specify which type of data values will be generated into which field of properties.
From example above we have two main properties which is ```users``` and ```companies```.
Properties could be structured as this three example depends on properties type
1. type is object
```sh
{
      "type": "object", //type of properties
      "minimum": 90, //minimum amount of generated data for this properties
      "maximum": 100, //maximum amount of generated data for this properties
      "properties": {} //list of children properties of this properties (usually children properties is fields of of main properties)
}
```
2. type is array
```sh
{
      "type": "array", //type of properties
      "minimum": 90, //minimum amount of generated data for this properties
      "maximum": 100, //maximum amount of generated data for this properties
      "items": {} //in here we define which type of array would be generated.
}
```
3. type not specified
```sh
{
      "value": "" //containing value of the properties
}
```
Lets try this schema to see the difference
```sh
{
  "type": "object",
  "properties": {
    "testTypeObject": {
      "type": "object",
      "minimum": 5,
      "maximum": 5,
      "properties": {
        "field1": {
          "value": "faker.randomNumber"
        },
        "field2": {
          "value": "faker.name"
        }
      }
    },
    "testTypeArray" : {
      "type": "array",
      "minimum": 5,
      "maximum": 5,
      "items":{
        "definition": "randNum"
      }
    },
    "testTypeNotSpecified": {
      "value": "faker.randomNumber"
    }
  },
  "required": ["testTypeObject","testTypeArray","testTypeNotSpecified"],
  "definitions": {
    "randNum": {
      "value": "faker.randomNumber"
    }
  }
}

```
Schema spec. above would create generated json data like this:
```sh
{
    "testTypeObject": [
        {
            "field1": 10617,
            "field2": "Kayla Salimah Kuswandari S.Pd"
        },
        {
            "field1": 52971316,
            "field2": "Laras Siska Widiastuti S.E.I"
        },
        {
            "field1": 8994,
            "field2": "Ulya Kusmawati"
        },
        {
            "field1": 9,
            "field2": "Emin Adriansyah"
        },
        {
            "field1": 583471862,
            "field2": "Yance Nova Aryani S.H."
        }
    ],
    "testTypeArray": [
        419393611,
        2825768,
        920,
        8,
        1446
    ],
    "testTypeNotSpecified": 30
}
```
### required
Here you will determine which main properties would be generated. If you see the example above, main schema is required ```["testTypeObject","testTypeArray","testTypeNotSpecified"]```  so all properties will be generated. 
If you change required to ```["testTypeObject","testTypeArray"]``` the data for ```testTypeNotSpecified``` will not be generated.
### definitions
here you will define a value. If you see the example above, ```testTypeArray``` ```items``` using the ```"definition": "randNum"``` which call a definition named ```randNum``` specified in definitions. This is useful if you want to reuse some custom value.