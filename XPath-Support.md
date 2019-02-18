XML builder implements parts of the DOM specification to allow running XPath queries against it. The DOM implementation does not currently support XML namespaces.

For example, by using the [`xpath`](https://github.com/goto100/xpath) module:

```js
var builder = require('xmlbuilder');
var xpath = require('xpath');

var doc = builder.create('book')
  .ele('title')
    .txt('The Book')
  .doc();

var titleNodes = xpath.select('//title', doc); // pass the XML document to XPath

console.log(nodes[0].localName); // 'title'
console.log(nodes[0].firstChild.data); // 'The Book'
console.log(nodes[0].toString()); // <title>The Book</title>
```