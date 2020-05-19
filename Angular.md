## Groups: 
1. dsNo1

## Overview

The AngularJS framework works by first reading the Hypertext Markup Language (HTML) page, which has an additional custom HTML attributes embedded into it. Angular interprets those attributes as directives to bind input or output parts of the page to a model that is represented by standard JavaScript variables. The values of those JavaScript variables can be manually set within the code, or retrieved from static or dynamic JSON resources.

AngularJS is built on the belief that declarative programming should be used to create user interfaces and connect software components, while imperative programming is better suited to defining an application's business logic. The framework adapts and extends traditional HTML to present dynamic content through two-way data-binding that allows for the automatic synchronization of models and views. As a result, AngularJS de-emphasizes explicit Document Object Model (DOM) manipulation with the goal of improving testability and performance.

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

## Why we choose Angular

Augular has become the most popular open source JavaScript framework in the world of web application development. Angular is undoubtedly a safe choice for developing new projects, Angular2.0  And One There is a big difference. in fact, Augular2.0  The evolutionary process is similar to that of Ember (known as SproutCore2.0 ）. Angular supports typescript language (provided by Microsoft, providing advanced functions such as type detection for JavaScript). In actual development, many developers are still using typescript. Many improvements of angular are expected to make angular the preferred framework for many enterprises Two It seems a bit risky at the moment, but I believe Angular2.0 The time is coming.

