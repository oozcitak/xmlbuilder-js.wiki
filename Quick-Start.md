Install the `xmlbuilder` package with `npm`:

``` sh
npm install xmlbuilder
```

Here is a simple XML document:

``` js
var builder = require('xmlbuilder');
var root = builder.create('root');
root.ele('xmlbuilder')
      .att('for', 'node-js')
      .ele('repo')
        .att('type', 'git')
        .txt('git://github.com/oozcitak/xmlbuilder-js.git') 
      .up()
    .up()
    .ele('test')
      .txt('complete');
    
console.log(root.end({ pretty: true }));
```

will result in:

``` xml
<?xml version="1.0"?>
<root>
  <xmlbuilder for="node-js">
    <repo type="git">git://github.com/oozcitak/xmlbuilder-js.git</repo>
  </xmlbuilder>
  <test>complete</test>
</root>
```

If you need to do some processing:

``` js
var root = builder.create('squares');
root.com('f(x) = x^2');
for(var i = 1; i <= 5; i++)
{
  var item = root.ele('data');
  item.att('x', i);
  item.att('y', i * i);
}
```

This will result in:

``` xml
<?xml version="1.0"?>
<squares>
  <!-- f(x) = x^2 -->
  <data x="1" y="1"/>
  <data x="2" y="4"/>
  <data x="3" y="9"/>
  <data x="4" y="16"/>
  <data x="5" y="25"/>
</squares>
```

See the [[Usage]] page for detailed instructions.