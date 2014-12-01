# JSON Builder Documentation

* [Motive](##Movite)
* [Simple Example](##Simple Example)
* [Extended Use Cases](##Extended Use Cases)
 * [Create object with all allowed JSON values](####Create object with all allowed JSON values)
 * [Creating multi level objects](####Creating multi level objects)

## Motive
The JSON Builder project aims to solve the problem of learning multiple ways to build JSON structures in Java. JSON Builder will help productivity if you often come across different [libraries](http://json.org/) that essentially build JSON structures and you don`t rely exclusively on serialization of objects when building those structures. It does this by providing its own method of building JSON structures for multiple JSON libraries. Current implementation includes support for GSON, Jackson and MongoDB. Not much code is required to support additional implementations.

## Simple Example
```
new JsonBuilder(new GsonAdapter()).
      array("string", "stringtwo").
      object("object", 7).build().toString();
```
Or
```
new JsonBuilder(new JacksonAdapter()).
      array("string", "stringtwo").
      object("object", 7).build().toString();
```
Returns
```
[
   "string",
   "stringtwo",
   {
      "object":7
   }
]
```
## Extended Examples
#### Creating array with all allowed JSON values
```
Object json = new JsonBuilder(new GsonAdapter).
      array("string", "stringtwo").
      array(5, 223).
      array(true, false).
      array((String) null, (String) null).
      array().array(4,6,9).up().
      object("object", 7).build();
return json.toString();
```
Returns
```
[
   "string",
   "stringtwo",
   5,
   223,
   true,
   false,
   null,
   null,
   [
      4,
      6,
      9
   ],
   {
      "object":7
   }
]
```
json is instance of com.google.gson.JsonArray

#### Creating multi level objects
```
Object json = new JsonBuilder(new MongoDbAdapter()).
        object("first").
          object("second").
            object("third", "okk").build();
return json.toString();
```
Returns
```
{
   "first":{
      "second":{
         "third":"okk"
      }
   }
}
```
json is instance of com.mongodb.BasicDBObject