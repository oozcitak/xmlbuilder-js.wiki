### Initialization

An `XMLBuilder` instance is created by calling the `create` method of the export module:

```js
var doc = require('xmlbuilder').create();
```

The `create` method will return the new document object.

The root element of the XML document is created with the `begin` method. XML declaration and document type can also be specified:

```js
var root = doc.begin('root',
                     {'version': '1.0', 'encoding': 'UTF-8', 'standalone': true},
                     {'ext': 'hello.dtd'});
```

`begin` will return the newly created root node.

### Creating Child Nodes

Child nodes are created with the `element` method (can also be abbreviated to `ele` or `e`).

```js
var ele = root.ele('child',
                   'element text',
                   {'attribute': 'value',
                    'attribute2': 'value2'});
```

Element attributes and text are optional and can be specified later with the `att` and `txt` methods.

There are also the `insertBefore` and `insertAfter` methods for creating child nodes. They accept the same arguments as the `element` method.

```js
var ele = root.ele('third')
              .insertBefore('first') // Insert the first node before third
              .insertAfter('second')); // Insert the second node after first
```

`element`, `insertBefore` and `insertAfter` will return the newly created child node.

### Deleting Nodes

Child nodes are deleted with the `remove` method.

```js
var ele = root.ele('delete me')
              .remove()
              .ele('child'));
```

`remove` will return its parent node.

### Attributes

Node attributes are created with the `attribute` method (can also be abbreviated to `att` or `a`). `attribute` will create a new attribute or overwrite the attribute value if it already exists.

```js
ele.att('attribute', 'value');
```

Attributes can be deleted with the `removeAttribute` method.

```js
ele.removeAttribue('attribute');
```

`att` and `removeAttribute` will return the parent node.

### Text Nodes

Text nodes are created with the `text` method (can also be abbreviated to `txt` or `t`).

```js
ele.txt('element text');
```

`txt` will return its parent node.

### Raw Text Nodes

Raw text nodes are created with the `raw` method (can also be abbreviated to `r`).

```js
ele.raw('this will not be escaped');
```

`raw` will return its parent node.

### CDATA Nodes

CDATA nodes are created with the `cdata` method (can also be abbreviated to `dat` or `d`). The `value` should not include  CDATA delimiters

```js
ele.dat('this will be surrounded by CDATA delimiters');
```

`dat` will return its parent node.

### Comment Nodes

XML comments are created with the `comment` method (can also be abbreviated to `com` or `c`).

```js
ele.com('some comment here');
```

`com` will return its parent node.

### Traversing the Document Tree

Each call to `ele` will return the newly created child node. The `up` method provides a means to return back to the parent node after creating the child node (can also be abbreviated to `u`).

```js
root.ele('child')
  .up() // we are back at the root element
  .txt('root element text');
```

There are also the `prev` and `next` methods which return the node before and after the current node. The `root` method can be used to get to the document's root node from anywhere in the document.

```js
root.ele('first')
    .up()
    .ele('second')
    .prev() // returns first
    .next() // returns second
    .root()); // returns root
```

The `doc` method will return the XML document itself. `doc` can be called from anywhere in the document.

```js
root.doc().toString(); // Convert the entire document to string
```

### Converting to String

Once the XML document is created, it can be converted to a string by calling the `toString` method of the document. The document object is returned by the `create` method, or you can call `doc` from anywhere in the document to get the document object.

```js
root.doc().toString({ 'pretty': true, 'indent': '  ', 'newline': '\n' });
```