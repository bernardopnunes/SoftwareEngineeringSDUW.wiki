## Groups: 
1. The beauties

# Brief Introduction

(y)<br>
The bottle is a fast, simple, and lightweight WSGI micro web-framework for Python. It is distributed as a single file module and has no dependencies other than the Python Standard Library.<p>
The Bottle framework can be roughly divided into the following parts:<br>
### 1、Routing: <br>
* handle different requests with some designated functions;<br>
* support for clean and dynamic URLs;<br>
* make requests to function-call mapping;<br>

### 2、Templates:
* render the special syntax in the template into a string;<br>
* have a fast and pythonic built-in template engine, and importantly the template engine of Bottle can be arbitrarily specified, including mako, jinja2, cheetah;

### 3、Utilities:
* have some components to provide information related to processing requests, which could help to access data conveniently
* files, cookies, headers, and other HTTP-related metadata

### 4、Server:
* support multiple WSGI-based default services by a built-in HTTP development server
<br>

# “Hello World” in a bottle

```
from bottle import route, run
@route('/hello/:name')
def index(name='World'):
    return '<b>Hello %s!</b>' % name
run(host='localhost', port=8080)
```
Run this script, visit http://localhost:8080/hello and you will see “Hello World!” 
# Install
Because Bottle is a  micro Web framework, this framework consists of only one .py file, it does not depend on other libraries, so you can download the bottle.py file directly into the project folder.

#### If you use the Linux:
Bottle official recommended installation method:
```
 $ wget http://bottlepy.org/bottle.py
```
This command will get the latest code from the development version, which contains all the latest features.
If you want a more stable environment, you can download the stable version of the distribution provided in PyPI, using PIP (recommended), easy install, or package manager.
```
$ sudo pip install bottle              # recommended
$ sudo easy_install bottle             # alternative without pip
$ sudo apt-get install python-bottle   # works for debian, ubuntu, ...
```
Also, if you need a python2.5 or newer include running the bottle application if you don't have the root user's permission to install the package, it is recommended that you use virtualenv. I prefer to use virtualenvwrapper, which can be viewed as an enhanced version of virtualenv.

#### windows:
Unfortunately, my computer system is Windows, so I just call my cmd and use the pip: 
```
pip install bottle
```
Now you just add it to your .py file
```
from bottle import Bottle
```
then you can use it ~
## Request Routing:
## Accessing Request Data 
Cookies, HTTP headers, HTML < form > Fields and other request data can be obtained through the global request object, which saves the current request data at any time. As long as it is accessed in a routing callback function, it can even work in a multi-threaded environment.
### HTTP  Header
All HTTP headers sent by clients (such as referer, agent or accept language) are saved in a WSGIHeaderDict, which can be accessed through BaseRequest.headers  property to get. WSGIHeaderDict is dictionary based and its keys are not case sensitive:
```
from bottle import route,request
@route(‘js_ajax’)
def is_ajax():
   if request.header.get(‘X-Requested-With’)==’XMLHttpRequest’:
      return ‘This is an AJAX request’
   else:
      return ‘This is a normal request’
``````

### Cookies
Cookies are small pieces of text stored in the client browser, and each request will return them to the server. They can be used to store some state information of multiple requests (HTTP itself is stateless), but they cannot be used to store security related things. They are easily tampered with by the client.
All cookies sent back by clients can be sent through BaseRequest.cookies   to get. The following example shows a simple cookie based traffic counter:
```
from bottle import route,request,response
@route(‘/counter’)
def counter():
   count=int(request.COOKIES.get(‘counter’,’0’))
   count+=1
   response.set_cookie(‘counter’,str(count))
   return ‘You visited this page {} times’.format(count)
```

### FILE UPLOADS
To support file uploads, we have to change the <form> tag a bit. First, we tell the browser to encode the form data in a different way by adding an enctype="multipart/form-data" attribute to the <form> tag. Then, we add <input type="file" /> tags to allow the user to select a file. Here is an example:
```
<form action="/upload" method="post" enctype="multipart/form-data">
  Category:      <input type="text" name="category" />
  Select a file: <input type="file" name="upload" />
  <input type="submit" value="Start upload" />
</form>
```
Bottle stores file uploads in BaseRequest.files as FileUpload instances, along with some metadata about the upload. Let us assume you just want to save the file to disk:
```
@route('/upload', method='POST')
def do_upload():
    category   = request.forms.get('category')
    upload     = request.files.get('upload')
    name, ext = os.path.splitext(upload.filename)
    if ext not in ('.png','.jpg','.jpeg'):
        return 'File extension not allowed.'

    save_path = get_save_path_for_category(category)
    upload.save(save_path) # appends upload.filename automatically
    return 'OK'
```
