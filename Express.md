
## express

### 静态资源托管

express提供了一个非常好用的函数，叫做express.static(),通过它，我们可以非常方便地创建一个静态资源服务器，例如，通过如下代码就可以将public目录下的图片、CSS文件、JavaScript文件对外开放访问了。
~~~
//导入express
const express = require('express')
//创建web服务器
const app = express()
app.use(express.static('public'))

~~~

注意：Express在指定的静态目录中查找文件，并对外提供资源的访问路径。因此，存放静态文件的目录名不会出现在URL中。
**挂载路径前缀**，如果希望再托管的静态资源访问路径之前，挂载路径前缀，则可以使用如下的方式：
~~~

app.use('/public', express.static('public'))

~~~


### 跨域处理

Access-Control-Allow-Origin demo
~~~
res.header('Access-Control-Allow-Origin', 'http://127.0.0.1:5500')
~~~

### 关于cors：Access-Control-Allow-Origin通配符子域，端口和协议
CORS规范是全有或全无。它只支持*，null或确切的协议+域+端口：http：//www.w3.org/TR/cors/#access-control-allow-origin-response-header

###  [JsRender Node.js Quickstart](https://www.jsviews.com/#jsr-node-quickstart)

#### Install jsrender:
~~~
$ npm install jsrender --save

~~~

#### Defining templates as .html files
JsRender templates can be stored directly in the file system (e.g. as .html, .jsr. or .jsrender files).

Let’s rewrite the example above, but store the template as an .html file rather than compile it from a string:

Template: ./templates/myTemplate.html – with contents:
~~~
Name - {{:name}}<br/>
~~~

Code: JsRender recognizes file paths, so you can write:

~~~

var jsrender = require('jsrender');

var tmpl = jsrender.templates('./templates/myTemplate.html'); // Compile the template from file

var html = tmpl.render({name: "Jim"}); // Render
// result: Name - Jim<br/>

...
res.send(html);

~~~

But alternatively you can register JsRender as template engine for Express:

~~~
var jsrender = require('jsrender');

app.engine('html', jsrender.__express); // Set JsRender as template engine for .html files
app.set('view engine', 'html'); 
app.set('views', __dirname + '/templates'); // Folder location for JsRender templates for Express

~~~

Render template ./templates/myTemplate.html – content: Name - {{:name}}<br/>:

~~~
app.get('/...', function(req, res) {
  res.render('myTemplate', {name: "Jim"}); 
  // result: Name - Jim<br/>
});

~~~


#### Demo
~~~ node jsrender

var jsrender = require('jsrender');


var data = { name: "Jim" };

// Compile template from markup string
var tmpl1 = jsrender.templates('tmpl1 Name: {{:name}}');
console.log(tmpl1(data));

// Compile template from markup string
var tmpl2 = jsrender.compile('tmpl2 Name: {{:name}}');
console.log(tmpl2(data));

// Compile template from markup string, and provide options
var tmpl3 = jsrender.compile('tmpl3 Name: {{upper:name}}', {
    converters: { upper: function (val) { return val.toUpperCase(); } }
});
console.log(tmpl3(data));

// Compile template from markup string, and provide options
var tmpl4 = jsrender.templates({
    markup: 'tmpl4 Name: {{upper:name}}',
    converters: { upper: function (val) { return val.toUpperCase(); } }
});
console.log(tmpl4(data));
~~~
