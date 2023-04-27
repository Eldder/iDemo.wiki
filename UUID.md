random id for JavaScript

use node-uuid
~~~JavaScript
// 
// npm install node-uuid
var uuid = require('node-uuid');

var uuid = uuid.v4();
console.log('node-uuid : ' + uuid);
console.log(uuid.substring(24));

~~~

use nedb lib
~~~JavaScript
var customUtils = require('nedb/lib/customUtils')

console.log('nedb/lib/customUtils : ' + customUtils.uid(16));
~~~