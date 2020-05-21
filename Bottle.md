## Groups: 
1. The beauties

# Brief Introduction

(y)<br>
Bottle is a fast, simple and lightweight WSGI micro web-framework for Python. It is distributed as a single file module and has no dependencies other than the Python Standard Library.<p>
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
* files, cookies, headers and other HTTP-related metadata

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
In addition, if you need a python2.5 or newer include to run the bottle application if you don't have the root user's permission to install the package, it is recommended that you use virtualenv. I prefer to use virtualenvwrapper, which can be viewed as an enhanced version of virtualenv.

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

