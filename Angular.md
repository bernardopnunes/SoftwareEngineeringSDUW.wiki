## Groups: 
1. dsNo1
2. Beauty and the Beast

## Catalog
* <a href="#Over"> Overview </a>
* <a href="#DH"> Development History of Angular </a>
* <a href="#Desin"> Design of Angular </a>
* <a href="#Why"> Why we choose Angular </a>


<a id="Over" />

## Overview

The AngularJS framework works by first reading the Hypertext Markup Language (HTML) page, which has an additional custom HTML attributes embedded into it. Angular interprets those attributes as directives to bind input or output parts of the page to a model that is represented by standard JavaScript variables. The values of those JavaScript variables can be manually set within the code, or retrieved from static or dynamic JSON resources.

AngularJS is built on the belief that declarative programming should be used to create user interfaces and connect software components, while imperative programming is better suited to defining an application's business logic. The framework adapts and extends traditional HTML to present dynamic content through two-way data-binding that allows for the automatic synchronization of models and views. As a result, AngularJS de-emphasizes explicit Document Object Model (DOM) manipulation with the goal of improving testability and performance.

### Brief description
* Angularjs binds application data to HTML elements.
* Angularjs can clone and duplicate HTML elements.
* Angularjs can hide and display HTML elements.
* Angularjs can add code "behind" HTML elements.
* Angularjs supports input validation.

<a id="DH" />

## Development History of Angular

![icon](https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1589990138124&di=99c0adc6d221882c77cda15214f8dee7&imgtype=0&src=http%3A%2F%2Fstatic.open-open.com%2Fnews%2FuploadImg%2F20151209%2F20151209141235_284.jpg)

AngularJS used to be the “golden child” among JavaScript frameworks, as it was initially introduced by Google corporation in 2012. It was built with the Model-View-Controller concept in mind, though authors of the framework often called it “Model-View-*” or even “Model-View-Whatever”.

AngularJS became popular very quickly and received a lot of traction. Still, its maintainers decided to take another step further and proceeded to develop a new version which was initially named Angular 2 (later, simply Angular without the “JS” part). It’s no coincidence the framework received a new name: actually, it was fully re-written and redesigned, while many concepts were reconsidered.

The first stable release of Angular 2 was published in 2016, and since then AngularJS started to lose its popularity in favor of a new version. One of the main features of Angular 2 was the ability to develop for multiple platforms: web, mobile, and native desktop (whereas AngularJS has no mobile support out of the box).

Then, to make things even more complex, by the end of 2016, Angular 4 was released. And Angular 5 was released in November 2017. It is also backwards compatible with prior Angular versions. Angular 6 should be released quite soon, hopefully giving us even more cool features and enhancements.

<a id="Desin" />

## Design of Angular
Angular is one of the most popular frameworks, and it has four features.

### MVC model

Angular follows the MVC mode of software engineering, and encourages loose coupling among presentation, data, and logic components. Through dependency injection, angular brings traditional services to web applications on the client side, such as view independent control. Therefore, the back end reduces many burdens and produces lighter web applications.

### Two-way binding
Angularjs is based on the belief that declarative programming should be used to build user interface and write software, while directive programming is very suitable to represent business logic. The framework adopts and extends traditional HTML. It adapts dynamic content through bidirectional data binding, which allows automatic synchronization between model and view, Angularjs makes DOM operations less important and improves testability.

### Dependency injection
Dependency (DI for short) is a design pattern. It means that other objects that an object depends on do not need to be created manually, but only need to "shout a voice". When this object is created, its dependent objects are automatically created and injected by the framework. In fact, it is only a rule at least. All service and provider objects in the module can implement Di according to the parameter name
Note: spring's Di dependency injection is to inject one bean into another bean, while another bean does not need new to get this bean, and does not need to create it. The same is true in Angularjs.

### Modular design
High cohesion low coupling rule high cohesion: functions within a module are all functions on one hand, and the functions to be solved are similar.
* Official templates:ng(core module), ngroute (route), nganimate (animation effect)
* User defined module:angular.module ('module name ', {})



<a id="Why" />

## Why we choose Angular

### Connection with HTML
Adding too much logic to HTML is not a good practice. Angularjs only places the binding, not the logic. 
Angularjs is unique in that it embraces HTML / CSS, while other frameworks provide their own APIs, which deviate from HTML. Angularjs embodies the declarative programming paradigm in all frameworks. Declarative programming is very suitable for writing user interface, and writing logic is given to JavaScript.
Angularjs allows you to extend HTML, so any problems you encounter in using Angularjs can be easily overcome.

### Process
Augular has become the most popular open source JavaScript framework in the world of web application development. Angular is undoubtedly a safe choice for developing new projects, Angular2.0  And One There is a big difference. in fact, Augular2.0  The evolutionary process is similar to that of Ember (known as SproutCore2.0 ）. Angular supports typescript language (provided by Microsoft, providing advanced functions such as type detection for JavaScript). In actual development, many developers are still using typescript. Many improvements of angular are expected to make angular the preferred framework for many enterprises Two It seems a bit risky at the moment, but we believe Angular2.0 The time is coming.

