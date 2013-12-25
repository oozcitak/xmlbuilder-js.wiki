The XML prolog is usually created with the `create` method.
``` js
var root = require('xmlbuilder').create('xbel',
                     { version: '1.0', encoding: 'UTF-8'},
                     { pubid: '+//IDN python.org//DTD XML Bookmark Exchange Language 1.0//EN//XML', 
                       sysid: 'http://www.python.org/topics/xml/dtds/xbel-1.0.dtd'
                     }
                  );
```
The resulting XML will be:
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE xbel PUBLIC "+//IDN python.org//DTD XML Bookmark Exchange Language 1.0//EN//XML"
                      "http://www.python.org/topics/xml/dtds/xbel-1.0.dtd">
<xbel/>
```
### XML Declaration
The XML declaration can be created at a later time by calling `declaration` from anywhere in the document (can also be abbreviated to `dec`).
``` js
builder.create('root')
  .dec('1.0', 'UTF-8', true)
  .ele('node');
```
The resulting XML will be:
``` xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<root>
  <node/>
</root>
```
The `dec` method will return the root node.
### Document Type Definition
The DTD can also be created at a later time by calling `doctype` from anywhere in the document (can also be abbreviated to `dtd`).
``` js
var dtd = root.dtd('pubID', 'sysID');
```
Calling `dtd` with both a public identifier and a system identifier will create a public DTD:
``` js
builder.create('HTML')
  .dtd('-//W3C//DTD HTML 4.01//EN', 
       'http://www.w3.org/TR/html4/strict.dtd');
```
The resulting XML will be:
``` xml
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
    "http://www.w3.org/TR/html4/strict.dtd">
```
Calling `dtd` with a single argument (system identifier) will create a private DTD:
``` js
builder.create('math')
  .dtd('http://www.w3.org/Math/DTD/mathml1/mathml.dtd')
```
The resulting XML will be:
``` xml
<!DOCTYPE math SYSTEM "http://www.w3.org/Math/DTD/mathml1/mathml.dtd">
```
Calling `dtd` without arguments will create an empty DTD:
``` js
builder.create('html').dtd();
```
``` xml
<!DOCTYPE html>
```
The `dtd` method will return the DTD object. To continue building the XML nodes, either `up` or `root` can be called to go back to the root element.
#### DTD Internal Subset
An internal subset can be created by calling declaration functions described below inside the `dtd`.
``` js
builder.create('html')
  .dtd()
    .com('internal subset')
    .ele('title', '(#PCDATA)')
  .up()
  .ele('body');
```
The resulting XML will be:
``` xml
<?xml version="1.0"?>
<!DOCTYPE html PUBLIC "+//IDN python.org//DTD XML Bookmark Exchange Language 1.0//EN//XML"
    "http://www.python.org/topics/xml/dtds/xbel-1.0.dtd" [
  <!-- internal subset -->
  <!ELEMENT body (#PCDATA)>
]>
<html>
  <body/>
</html>
```
#### Element Type Declarations
Element type declarations can be created by calling `element` inside the DTD (can also be abbreviated to `ele`).
``` js
dtd.ele('title', '(#PCDATA)');
```
`ele` will return its parent DTD object.
#### Attribute-List Declarations
Attribute-list declarations can be created by calling `attList` inside the DTD (can also be abbreviated to `att`).
``` js
dtd.att('img', 'height', 'CDATA', '#REQUIRED');
dtd.att('img', 'visible', '(yes|no)', '#DEFAULT', "yes");
```
`att` will return its parent DTD object.
#### Entity Declarations
General entity declarations can be created by calling `entity` inside the DTD (can also be abbreviated to `ent`).
``` js
dtd.ent('entityname', 'value');
dtd.ent('entityname', { sysID: 'http://www.myspec.com/ent' });
dtd.ent('entityname', { pubID: '-//MY//SPEC ENT//EN', sysID: 'http://www.myspec.com/ent', nData: 'entprg' });
```
Paremeter entity declarations can be created by calling `pEntity` inside the DTD (can also be abbreviated to `pent`).
``` js
dtd.pent('entityname', 'value');
dtd.pent('entityname', { sysID: 'http://www.myspec.com/ent' });
dtd.ent('entityname', { pubID: '-//MY//SPEC ENT//EN', sysID: 'http://www.myspec.com/ent' });
```
`ent` and `pent` will return the parent DTD object.
#### Notation Declarations
Notation declarations can be created by calling `notation` inside the DTD (can also be abbreviated to `not`).
``` js
dtd.not('fs', { sysID: 'http://my.fs.com/reader' });
dtd.not('fs-nt', { pubID: 'FS Network Reader 1.0', sysID: 'http://my.fs.com/reader' });
```
`not` will return its parent DTD object.
#### CDATA, Processing Instructions and Comments
CDATA, Processing instruction and comment nodes can be created inside the DTD by calling `dat`, `ins` and `com` respectively. Their usage is described in the [wiki](https://github.com/oozcitak/xmlbuilder-js/wiki).
#### Ending the DTD
Once the DTD is built, `root` or `up` is called to return to the XML root element and continue building the XML document.
``` js
dtd.root()
```
