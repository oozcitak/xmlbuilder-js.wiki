``` sh
npm install xmlbuilder
```

``` js
var xml = require('xmlbuilder')
            .create('root')
              .ele('hello', 'xml')
            .end(); // <?xml version="1.0"?><root><hello>xml</hello></root>
```

See the [[Quick Start]] guide or [[Usage]] page for more detailed instructions.