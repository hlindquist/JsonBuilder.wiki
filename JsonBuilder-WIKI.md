[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Homyk/JSON-Builder?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)
# JsonBuilder Documentation

* [Motive](#motive)
* [Simple Example](#simple-example)
* [Extended Examples](#extended-examples)
 * [Creating array with all allowed JSON values](#creating-array-with-all-allowed-json-values)
 * [Creating multi level objects](#creating-multi-level-objects)
* [Implementation notes](#implementation-notes)
* [Future developments](#future-developments)

## Motive
The JsonBuilder project aims to solve the problem of learning multiple ways to build JSON structures in Java. It will help productivity if you often come across different [libraries](http://json.org/) that essentially build JSON structures and you don`t rely exclusively on serialization of objects when building those structures. It does this by providing its own method of building JSON structures for multiple JSON libraries. Current implementation includes support for GSON, Jackson and MongoDB. Not much code is required to support additional implementations.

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
In this example, json is an instance of com.google.gson.JsonArray .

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
In this example, json is an instance of com.mongodb.BasicDBObject .

#### Creating json array with loops
```
JsonBuilder builder = new JsonBuilder(new JacksonAdapter()).
  object("array");
String[] values = {"string1", "string2", "string3"};
for(String value : values) {
  builder.array(value);
}
Object json = builder.build();
return json.toString();
```
Returns
```
{
  "array": [
    "string1",
    "string2",
    "string3"
  ]
}
```
In this example, json is an instance of org.codehaus.jackson.node.ObjectNode .

## How to build
JsonBuilder uses [gradle](https://gradle.org/) as it`s build tool. After cloning the project and if gradle is installed properly you can invoke:
```
gradle pack
```
The whole library will be buildt and output is found under build/libs/ (the expected "gradle build" command can not be used to assemble jars because of the subprojects structure).
It`s also possible to cut it down further by building code for only the libraries you use. Please understand that no extarnal libraries will be added in any case, as that should typically already be provided for in the project you choose to use JsonBuilder.
```
gradle pack -Plibs=gson,jackson
```
Will build a JsonBuilder that only supports gson and jackson if that is what you need. All current available variations are gson, jackson, jsonsimple, jsonsmart, minimaljson and mongodb.

## Where to download
You are welcome to download fully compiled versions at https://github.com/Homyk/JsonBuilder/releases

## Implementation notes
* JsonBuilder handles errors and edge cases gracefully, trying to create something meaningful and expected instead of throwing exceptions. This allows for a simpler and more forgiving API and smoother learning. Relying on tests to assert your assumptions is a good idea when developing against JsonBuilder.
* JsonBuilder adheres to the [JSON specification](http://json.org/) but allows implementation specific behavior when inserting objects cast to anything not matching the standard JSON types. Calling toString is the default behavior, but this allows ie. the MongoDB implementation to insert org.bson.types.ObjectId directly.
* Version will be bumped from 0.x to 1.x only when contributions from others are made and when I`m convinced the interface is simple and solid.

## Future developments
The features listed below will hopefully find its way into this or sister libraries
* Ability to navigate the builder's virtual structure
* Alternative way of building structures using JSON types instead of builder for those who don`t want to pass a builder up and down the stack.