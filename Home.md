``` sh
npm install xmlbuilder
```

``` js
var doc = require('xmlbuilder').create();
doc.begin('root')
  .ele('hello')
    .txt('xml');
console.log(doc.toString()); // <root><hello>xml</hello></root>
```

See the [[Quick Start]] guide or [[Usage]] page for more detailed instructions.