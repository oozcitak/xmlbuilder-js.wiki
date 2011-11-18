### Initialization

An `XMLBuilder` instance is created by calling the `create` method of the export module:

```js
var doc = require('xmlbuilder').create();
```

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

Element attributes and text are optional and can be specified when needed with the `att` and `txt` methods.

`ele` will return the newly created child node.

### Attributes

Node attributes are created with the `attribute` method (can also be abbreviated to `att` or `a`).

```js
ele.att('attribute': 'value');
```

`att` will return its parent node.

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
    .att('attribute', 'value')
    .txt('element text')
.up() // we are back at the root element
.txt('root element text');
```

### Converting to String

Once the XML document is created, it can be converted to a string by calling the `toString` method of the **root** element.

```js
root.toString({ 'pretty': true, 'indent': '  ', 'newline': '\n' });
```