Group:The Beauties

* <a href="#Django"> Django </a>
* <a href="#Bottle"> Bottle </a>
* <a href="#DisadvantagesDjango"> Disadvantages of Django </a>
* <a href="#DisadvantagesBottle"> Disadvantages of Bottle </a>
* <a href="#AdvantagesDjango"> Advantages of Django </a>
* <a href="#AdvantagesBottle"> Advantages of Bottle </a>
* <a href="#Summary"> Summary </a>


# Django

# Bottle
Bottle is a fast, simple and lightweight WSGI micro web-framework for Python. It is distributed as a single file module and has no dependencies other than the Python Standard Library.
The Bottle framework can be roughly divided into the following parts:Routing, Templates, Utilities, Server.

<a id="DisadvantagesDjango" />

# Disadvantages of Django
Django also has many disadvantages. Not all situations are suitable for Django.

## High integration 
Django also includes some functional modules that are not needed for lightweight applications. For lightweight development process, it is not as light as flask.            
## Over encapsulation
Django encapsulates many classes and methods. It can't see the internal code directly. It's easy to use directly, but it's difficult to change.            
## Performance disadvantage
Compared with the performance of C and C + +, Django has low performance. Of course, this is the impact of Python language. Other Python frameworks will have the same problem when the traffic increases to a large enough size.            
## Template problem
Django's template realizes complete separation of code and style, and does not allow Python code in the template, which reduces the modifiability of the template. For some programmers, flexibility may not be enough.            




# Disadvantage of Bottle



<a id="AdvantagesDjango" />

# Advantages of Django

Django takes care of much of the hassle of Web development.It’s free and open source.

## Ridiculously fast
Django was designed to help developers take applications from concept to completion as quickly as possible.

## Fully loaded
Django includes dozens of extras you can use to handle common Web development tasks. Django takes care of user authentication, content administration, site maps, RSS feeds, and many more tasks — right out of the box.

## Reassuringly secure
Django takes security seriously and helps developers avoid many common security mistakes, such as SQL injection, cross-site scripting, cross-site request forgery and clickjacking. Its user authentication system provides a secure way to manage user accounts and passwords.

## Exceedingly scalable
Some of the busiest sites on the planet use Django’s ability to quickly and flexibly scale to meet the heaviest traffic demands.

## Incredibly versatile
Companies, organizations and governments have used Django to build all sorts of things — from content management systems to social networks to scientific computing platforms.

# Advantage of Bottle

# Comparison

|Characteristic|Django|Bottle|
|:--------|:--------|:--------|
|Type| |Python microframework for building Web applications|
|Author|Adrian Holovaty and Simon Willison.|Marcel Hellkamp|
|Flexibility| |Very flexible and extremely simple. Doesn't force anything on developers.Just a .py file|
|RDBMS support| | |Bottle has no built-in ORM framework. It leaves it up to developers to choose a library like SQLAlchemy or extensions such as Macaron.
|REST support| | |Bottle has no built-in support but can be implemented easily.
|Security| | |Bottle has no built-in protection. Bottle is a minimalist framework. It must be handled by developers themselves or by using 3rd party extensions.
|Popularity| |In terms of quantity, the number of projects using Bottle is smaller than that using Django.|
|Performance| |The performance of the Bottle is very fast.But extensions could have an adverse impact on the performance.But due to its minimal footprint, bottle is ideal for inclusion in other projects or for small projects such as rapid delivery of rest APIs.|
|Ease of Learning| |Straightforward and easy to learn. It has a good amount of tutorials online. |

# Summary
In fact, bottle is lighter, smaller, easier to get started and accepted by beginners. Bottle does not depend on any third-party python module and is easy to deploy. It has high performance and built-in basic needs for web development request, etc.).
In contrast, Django is more suitable for larger projects, which require a lot of back-end and front-end support, or when time plays a key role,for Django provides a large number of ready-made components.

