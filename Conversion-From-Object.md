Child nodes can also be created by passing an object to the `element` or `create` functions. Here is an example:
``` js
var obj = {
  person: {
    name: "John",
    '@age': 35,
    address: {
      city: "Istanbul"
    },
    '#list': [
      { phone: { '#text': "555-1234", '@type': 'home' } }, 
      { phone: { '#text': "555-1235", '@type': 'mobile' } }
    ],
    id: function() {
      return 42;
    }
  }
};

var builder = require('xmlbuilder');
var root = builder.create(obj);
```
The resulting XML will be:
``` xml
<?xml version="1.0"?>
<person age="35">
  <name>John</name>
  <address>
    <city>Istanbul</city>
  </address>
  <phone type="home">555-1234</phone>
  <phone type="mobile">555-1235</phone>
  <id>42</id>
</person>
```
### Objects
Objects will be expanded recursively and each name-value pair is converted to an XML node.
``` js
root.ele({
  person: { 
    name: "John"
  }
});
```
``` xml
<person>
  <name>John</name>
</person>
```
### Arrays
Arrays will also be expanded and each array item is converted to an XML node.
```js
root.ele({
  numbers: [ 
    "one", 
    "two",
    { three: { "@val": 3 } }
  ]
});
```
``` xml
<numbers>
  <one/>
  <two/>
  <three val="3"/>
</numbers>
```
### Functions
If a function is passed as an object value, it will be evaluated and its return value will be the node value.
``` js
root.ele({
  row: { 
    id: function() { return 42; }
  }
});
```
``` xml
<row>
  <id>42</id>
</row>
```
Functions can return objects and arrays which will be passed recursively to the `element` function to create child nodes.
``` js
root.ele({
  squares: function() {
    var results = [];
    for (var i = 1; i <= 5; i++) {
      results.push({ data: { '@x': i, '@y': i * i } });
    }
    return results;
  }
});
```
``` xml
<squares>
  <data x="1" y="1"/>
  <data x="2" y="4"/>
  <data x="3" y="9"/>
  <data x="4" y="16"/>
  <data x="5" y="25"/>
</squares>
```
### Decorators
XML attributes and special nodes are recognized with decorator strings. For example, if an object name starts with `@`, it will be converted to an XML attribute. Decorators can be customized while calling the `create` method. Default decorators are shown below.
``` js
var root = xmlbuilder.create(obj, {
  stringify: {
    convertAttKey: '@',
    convertPIKey: '?',
    convertTextKey: '#text',
    convertCDataKey: '#cdata',
    convertCommentKey: '#comment',
    convertRawKey: '#raw',
    convertListKey: '#list'
  }
});
```
Decorator strings will be ignored if the builder was created with the `ignoreDecorators` flag.
#### Attribute Decorator
Attribute decorator (default `@`) marks its name-value pair as an attribute. Those attributes are collected and applied to the parent node.
``` js
root.ele({ 
  person: {
    name: "John",
    "@age": 35
  }
});
```
``` xml
<person age="35">
  <name>John</name>
</person>
```
#### Processing Instruction Decorator
Processing instruction decorator (default `?`) marks its name-value pair as an XML processing instruction. Those instructions are collected and applied to the parent node.
``` js
root.ele({ 
  person: {
    name: "John",
    "?target": "content"
  }
});
```
``` xml
<?target content?>
<person>
  <name>John</name>
</person>
```
#### Text Decorator
Text decorator (default `#text`) marks its value as a text node.
``` js
root.ele({ 
  person: {
    name: "John",
    "#text": "Smith"
  }
});
```
``` xml
<person>
  <name>John</name>
  Smith
</person>
```
#### CData Decorator
CData decorator (default `#cdata`) marks its value as a CData node.
``` js
root.ele({ 
  person: {
    name: "John",
    "#cdata": "Smith"
  }
});
```
``` xml
<person>
  <name>John</name>
  <![CDATA[Smith]]>
</person>
```
#### Comment Decorator
Comment decorator (default `#comment`) marks its value as a comment node.
``` js
root.ele({ 
  person: {
    name: "John",
    "#comment": "Smith"
  }
});
```
``` xml
<person>
  <name>John</name>
  <!-- Smith -->
</person>
```
#### Raw Decorator
Raw decorator (default `#raw`) marks its value as a text node, but its contents will not be escaped.
``` js
root.ele({ 
  person: {
    name: "John",
    "#raw": "&<>&"
  }
});
```
``` xml
<person>
  <name>John</name>
  &<>&
</person>
```
#### List Decorator
List decorator (default `#list`) marks its value as a list of nodes. In this case, a parent node will not be created; list items will be appended to the immediate parent node. This is useful when multiple child nodes with the same name need to be created, since JS objects cannot contain duplicate keys.
``` js
root.ele({ 
  person: {
    name: "John",
    '#list': [
      { phone: "555-1234" },
      { phone: "555-1235" }
    ]
  }
});
```
``` xml
<person>
  <name>John</name>
  <phone>555-1234</phone>
  <phone>555-1235</phone>
</person>
```
`#list` can usually be omitted, since arrays are automatically expanded.
``` js
root.ele({ 
  person: [
    { name: "John" },
    { phone: "555-1234" },
    { phone: "555-1235" }
  ]
});
```
``` xml
<person>
  <name>John</name>
  <phone>555-1234</phone>
  <phone>555-1235</phone>
</person>
```